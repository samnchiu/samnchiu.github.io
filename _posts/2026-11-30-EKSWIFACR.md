---
title: 詳解 Amazon EKS 至 Azure Container Registry 跨雲無密碼認證
date: 2026-11-30 17:00:00 +0800
categories: [Blogging]
tags: [EKS,WIF,ACR,OIDC,UAMI,ESO]
media_subpath: /assets/img/posts/2026-11-30-EKSWIFACR/
mermaid: true
---

> AI 翻譯的 [English (英文版)](/posts/EKSWIFACR-EN/).

*理解跨雲之間如何利用 Workload Identity Federation 認證流程與 External Secret Object 自動輪替原理*

應用程式與系統透過無密碼的方式進行服務的認證，在這個AI時代已經越來越被重視。AI開發出來的效率即使再快，技術人員還是有其義務理解，介於系統與外部相依對象(資料庫帳號密碼\API Key 等都算是)之間的機密管理議題。

對於管理與規劃雲端資源架構與平台的團隊來說，同樣也會面臨基礎設施之間的認證授權議題。這些議題更需要在架構上被早期規劃，交付給開發團隊的那個運行環境才能及早提供相關能力。盡可能讓平台使用者在早期規畫時，有一致合規與安全的開發者體驗，對組織才是較為理想的做法。

這次的故事是來自於，內部在進行共用平台規劃時，遇到了架構上的取捨問題，團隊陷入了兩難之中。先簡單敘述環境如下：

1. 開發者程式碼都來自於 Azure DevOps Service。
2. 已經根據 Azure DevOps Service 各開發專案所屬 Project 規劃標準的 Azure Container Registry 以及具備權限的 Service Connection (使用專案專屬的 User Assigned Managed Identity / UAMI 授權) ，因此開發團隊的程式碼所建置出來的映像檔，已經可以推送至受控的 Azure Container Registry 中。
3. 平台團隊已經準備使用集中式的專案，以 GitOps + Argo CD + Helm Chart 的方式，讓開發團隊可在此進行佈署變更管理。
4. 內部預計準備了兩種 K8S 環境 `Azure Kubernetes Service` 與 `Amazon Elastic Kubernetes Service` 作為統一平台供開發者使用。
5. `Azure Kubernetes Service` 可以透過 Kubelet 所指派的 UAMI 下載多個 Azure Container Registry，已經做到無密碼化，顆粒度較大。

原本需要權衡的點則是：

- `Amazon Elastic Kubernetes Service` ：
  - 🤔`imagePullSecrets`(架構複雜度高) ：最常見，但存在統一密碼管理與到期輪替議題，可能須搭配 Secret Manager 或 Azure Key Valut + External Secret Object，但跨雲又存在該服務的跨雲身分驗證問題。
  - 🤔`ECR`(管理複雜度高)：可選擇定期同步ACR，並透過無密碼化讓kubelet ，但多一座設施就會存在獨立於 AWS 團隊身分與權限治理議題。

![alt text](1.png)
圖一　權衡

後來在探索下，發現了 `Amazon Elastic Kubernetes Service` 原生支援 Workload Identity Federation 的認證方式，顆粒度可以細緻到 Namespace。因此萌生了從這條路探索可行性。

## 第一階段：跨雲信任的研究

這次的探索標的是透過 Amazon EKS 所簽發的 Service Account JWT，利用 Workload Identity Federation 取得 Azure User Assigned Managed Identity 的 Access Token，進而取得 Azure Container Registry 的短效登入憑證，供 EKS 的 Container Runtime 拉取映像檔。

實驗用的範例程式與設定檔放在 [GitHub 範例程式庫](https://github.com/samnchiu/EKSWIFACR)。

> **關於實驗紀錄的時間戳。** 筆者在同一次端到端實驗中完成了權杖交換與映像檔拉取。撰寫本文時，筆者依照認證與權杖交換的流程重新整理實驗紀錄。因此，程式碼五、十、十二中的簽發時間（`iat`）與本文介紹各種權杖的順序不一致。這些 payload 用於說明實驗中觀察到的各種權杖，無法依時間戳串成一筆完整的交換紀錄。所有 JWT claim 值均照錄原始紀錄。

後續文章將使用較多的縮寫，列舉如下：

- `Amazon Elastic Kubernetes Service`：**EKS**
- `Azure Kubernetes Service`： **AKS**
- `User Assigned Managed Identity`： **UAMI**
- `Azure Container Registry`：**ACR**
- `Workload Identity Federation`：**WIF**

### EKS 的 WIF 支援

**筆者使用的命令列為 `PWSH`，並已經透過 aws login 登入，並且已經進入 EKS 可以執行 kubectl 相關指令，因此這些前置動作就不特別說明，直接進入到 EKS 執行相關動作與說明。**

> https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html
>
> Amazon EKS hosts a **public OIDC discovery endpoint** for each cluster that contains the signing keys for the ProjectedServiceAccountToken JSON web tokens so external systems, such as IAM, can validate and accept the OIDC tokens that are issued by Kubernetes.

從上面的原廠文件中可以得知，每個 EKS Cluster 本身就具備公開的 OIDC Discovery Endpoint，可供外部身分系統驗證 Kubernetes ServiceAccount 所簽發的 JWT。這表示筆者可以透過 EKS 所簽發出來的 JWT ，帶著 Azure 已經設定好的 UAMI ClientID，理論上就可以取得 Azure Cloud 上的 `Access Token`。如果可以跨雲取得身分，那後續可以做的跨雲認證的任務，就會變得相對簡單。

#### 事前準備：建立 EKS 的 Namespace 與 ServiceAccount

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: acr-wif-lab
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sa-acr-pull
  namespace: acr-wif-lab
automountServiceAccountToken: false
```
程式碼一　Namespace And ServiceAccount

```powershell
PS D:\kubernetes> kubectl apply -f .\namespace-service-account.yaml
namespace/acr-wif-lab created
serviceaccount/sa-acr-pull created
```
程式碼二　建立NS 以及SA 

在開始實驗之前，會先需建立 Namespace And ServiceAccount，讀者可以參考 \Kubernetes\namespace-service-account.yaml

#### 實驗一：取得 EKS 所提供的 JWT 

首先，先找到 EKS 的公開 OIDC Endpoint。

```powershell
PS D:\POC> $issuer = aws eks describe-cluster `
>>     --name eks-azure-wif-lab `
>>     --region us-east-1 `
>>     --query "cluster.identity.oidc.issuer" `
>>     --output text
PS D:\POC> $issuer
https://oidc.eks.us-east-1.amazonaws.com/id/C0220F4B83977C3BECD67D4486824378
```
程式碼三　取得EKS Issuer


關鍵字是 `https://oidc.eks.us-east-1.amazonaws.com/id/C0220F4B83977C3BECD67D4486824378`，這代表的是筆者在這次POC 中所建立起來的 EKS OIDC 公開的 OIDC Discovery Endpoint 中的簽發者(Issuer)。這個關鍵可以先記錄起來。除了待會取得 JWT 要確認 Issuer 以外，同時在 Azure `UAMI` 設定的時候，也會使用到。

```powershell
PS D:\POC> $namespace = "acr-wif-lab"
PS D:\POC> $serviceAccount = "sa-acr-pull"
PS D:\POC> $audience = "api://AzureADTokenExchange"
PS D:\POC> $k8sToken = kubectl create token $serviceAccount `
>>     --namespace $namespace `
>>     --audience $audience `
>>     --duration 10m
```
程式碼四　取得EKS 短效期JWT

程式碼四示範了，要如何取得 EKS 中的短效期JWT，首先要先確認其 Payload 是否正確。

```json
{
  "aud": [
    "api://AzureADTokenExchange"
  ],
  "exp": 1795767724,  // Fri Nov 27 2026 16:22:04 GMT+8
  "iat": 1795767124,  // Fri Nov 27 2026 16:12:04 GMT+8 
  "iss": "https://oidc.eks.us-east-1.amazonaws.com/id/C0220F4B83977C3BECD67D4486824378",
  "jti": "f58859db-5112-4e01-9e1b-b687c1eb356c",
  "kubernetes.io": {
    "namespace": "acr-wif-lab",
    "serviceaccount": {
      "name": "sa-acr-pull",
      "uid": "79c6ccc2-86c1-419a-bde4-5b0bc55e5a57"
    }
  },
  "nbf": 1795767124,
  "sub": "system:serviceaccount:acr-wif-lab:sa-acr-pull"
}
```
程式碼五　EKS 的JWT Payload

Payload 中可以看到幾個關鍵：

1. **exp**（Expiration Time，過期時間）扣掉 **iat** （Issued At，簽發時間）為指令要求的 10 分鐘。
2. **iss** (Issuer) 簽發者正確。
3. **aud** ,**namespace** 以及 **serviceaccount** 都正確。

這代表AWS 原廠文件所載名的JWT，確實可以使用手動的方式取出，這也代表**WIF**的第一步已經成立。接下來則要確認公開的 OIDC Discovery Endpoint ，是否能在 Azure EntraID 端接收到 JWT 交換當下，向其公開位置確認其有效性。

下一步就可以透過這個 JWT 與 EntraID 進行交換，但還是有一些前置作業會需要進行。

#### 實驗二：註冊UAMI

在與 EntraID 互動之前，必須要先建立一組 UAMI，筆者使用微軟的Bicep 作為建立資源的 IaC 描述語言已經很習慣了，因此讀者參考 `/azure` 資料夾下的 main.bicep 以及 main.bicepparam 檔案，筆者簡述如下，並展現資源結果。

```powershell
using './main.bicep'  #呼叫主檔
param uamiName = 'uami-eks-acrpull-lab' #UAMI 名稱
param federatedCredentialName = 'fic-eks-acrpull-lab' #WIF名稱
param oidcIssuer = 'https://oidc.eks.us-east-1.amazonaws.com/id/C0220F4B83977C3BECD67D4486824378'  #Issuer
param kubernetesNamespace = 'acr-wif-lab'  #namespace
param kubernetesServiceAccountName = 'sa-acr-pull'  #ServiceAccount
```
程式碼六　Bicepparam 的說明

程式碼六僅有展現出部分的`bicepparam`，可以把 `bicepparam` 視為一個參數輸入檔，而 `.bicep` 則乘載了要建立的相關資源與其相依性。這種設計可以讓同樣的資源被描述在 `.bicep`。當需求來臨要建立多組資源時，可以透過參數化的方式建立。非常適合用在雲端團隊需要建立大量類似資源時，先準備好的一個描述檔案，該次需求就以參數檔的形式作為討論後直接執行。

```powershell
// Built-in Role: AcrPull
var acrPullRoleDefinitionId = subscriptionResourceId(
  'Microsoft.Authorization/roleDefinitions',
  '7f951dda-4ed3-4680-a7ca-43fe172d538d'
)

// 3. AcrPull Role Assignment at Resource Group Scope
resource acrPullRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, uami.id, acrPullRoleDefinitionId)
  properties: {
    roleDefinitionId: acrPullRoleDefinitionId
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}
```
程式碼七　Bicep主檔部分說明

程式碼七則是在說明，筆者在自己的訂閱下的資源群組`rg-argocd-lab`，原已存在一個 `ACR`。這次做的是在建立`UAMI`的當下，將這個 `UAMI` 在資源群組層級下，直接授予`AcrPull`的權限。資源群組則是在佈署時會指定。接下來就是執行佈署指令。

```powershell
PS D:\POC> $subscriptionId = "51befb95-fb06-4561-ad1e-1b867e7791c2"
PS D:\POC> $resourceGroup = "rg-argocd-lab"
PS D:\POC\azure> az deployment group create `
>>                 --resource-group $resourceGroup `
>>                 --parameters main.bicepparam
```
程式碼八　建立UAMI 並授權

指令完成後，可以看見在 Azure 端的準備已經就緒。

> 註：UAMI Client ID 為：`c727e619-0c58-4da6-aa79-aa0d03e0f579`

![alt text](2.png)
_圖二　UAMI 的同盟認證_

![alt text](3.png)
_圖三　UAMI 的 AcrPull 授權_

#### 實驗三：帶著JWT Token 取得權限

AWS `EKS` 端的JWT 已經準備就緒，Azure `UAMI` 與 `ACR` 也都已經就緒，接下來就是進行一連串的token 交換之旅。(警告，複雜度高，如果想要提早入眠可以閱讀此篇，必然有助益。

```powershell
PS D:\POC> $tenantId = "b16b177a-45d8-4d3b-86a7-57c660a4b5f4"
PS D:\POC> $clientId = "c727e619-0c58-4da6-aa79-aa0d03e0f579"
PS D:\POC> $entraTokenEndpoint = "https://login.microsoftonline.com/$tenantId/oauth2/v2.0/token"
PS D:\POC>
PS D:\POC> $entraResponse = Invoke-RestMethod `
>>          -Method Post `
>>          -Uri $entraTokenEndpoint `
>>          -ContentType "application/x-www-form-urlencoded" `
>>          -Body @{
>>              client_id = $clientId
>>              scope = "https://containerregistry.azure.net/.default"
>>              grant_type = "client_credentials"
>>              client_assertion_type = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer"
>>              client_assertion = $k8sToken   #這裡帶入程式碼四取回的k8sToken
>>          }
PS D:\POC>
PS D:\POC> $entraAccessToken = $entraResponse.access_token
```
程式碼九　帶著EKS 發出的JWT 取得EntraID 的Access JWT

```json
{
  "aud": "https://containerregistry.azure.net",
  "iss": "https://sts.windows.net/b16b177a-45d8-4d3b-86a7-57c660a4b5f4/",
  "iat": 1795766905, #Fri Nov 27 2026 16:08:25 GMT+08
  "nbf": 1795766905, #Fri Nov 27 2026 16:08:25 GMT+08
  "exp": 1795853605, #Sat Nov 28 2026 16:13:25 GMT+08
  "appid": "c727e619-0c58-4da6-aa79-aa0d03e0f579",
}
``` 
程式碼十　entraAccessToken 的部分Payload

程式碼九與十可以看出，來自於AWS `EKS` 的 JWT 成功被交換為 `EntraID` 所發出的 Access JWT。這已經證實了介於 `AWS` 與`Azure` 之間的跨雲聯盟認證是可行的。不過到目前為止，尚未完成任務，因為最終標的是需要取得`ACR` 的存取權，在此僅有取得EntraID 的身份證明而已。下一步則是往`ACR` 端進行JWT 的再次交換。另外讀者可以關注到，在`aud` 代表 Token 的預期接收者，實際資源授權由 IAM 決定，所以這把JWT 拿去做其他資源的授權就會被以權限不足而被拒絕。


```powershell

PS D:\POC> $acrServer = "acrargocdzsj5niyfgspmw.azurecr.io"
PS D:\POC> $image = "$acrServer/hello-api:474b18ca"
PS D:\POC> $acrResponse = Invoke-RestMethod `
>>     -Method Post `
>>     -Uri "https://$acrServer/oauth2/exchange" `
>>     -ContentType "application/x-www-form-urlencoded" `
>>     -Body @{
>>         grant_type = "access_token"
>>         service = $acrServer
>>         tenant = $tenantId
>>         access_token = $entraAccessToken
>>     }
PS D:\POC> $acrRefreshToken = $acrResponse.refresh_token
```
程式碼十一　取得ACR Refresh Token

```json
{
  "jti": "d19f0289-2828-42c9-83ab-8990f0f9e7b8",
  "sub": "5bbc5eb5-3b7f-4607-9e61-b4b317306d51",
  "nbf": 1795766370, // Fri Nov 27 2026 15:59:30 GMT+08
  "exp": 1795778070, // Fri Nov 27 2026 19:14:30 GMT+08
  "iat": 1795766370, // Fri Nov 27 2026 15:59:30 GMT+08
  "iss": "Azure Container Registry",
  "aud": "acrargocdzsj5niyfgspmw.azurecr.io",
  "grant_type": "refresh_token",
}
```
程式碼十二　ACR Refresh Token 的部分Payload

程式碼十一與十二，已經成功取回 ACR 的 Refresh JWT。接著會將 ACR 的這個 Refresh Token 放進 imagePullSecret。Docker 或 Kubernetes Container Runtime 會在需要拉取 Image 時，使用這個登入憑證向 Registry 取得相應的 Access Token。

>註：根據 Azure Container Registry 官方文件，Registry Client 可以使用 ACR Refresh Token，依據實際存取的 Repository 與 Action，取得對應 Scope 的 ACR Access Token，再執行 Image Pull。
> 
> Kubernetes 本身並不負責 Token 的交換，而是透過 Kubelet 將登入憑證傳遞給 Container Runtime，由 Container Runtime 與 Registry 完成認證流程。
> 參考資料：https://azure.github.io/acr/AAD-OAuth.html#authenticating-to-a-registry-with-azure-cli


最後，來將這個 `refresh_token` 佈署至 secret 物件，供稍後 kubectl apply 的時候使用(參考程式碼十一)。

```powershell
PS D:\POC\> $acrUsername = "00000000-0000-0000-0000-000000000000"
PS D:\POC\>
PS D:\POC\> $dockerConfig = @{
>>     auths = @{
>>         $acrServer = @{
>>             username = $acrUsername
>>             password = $acrRefreshToken
>>             auth = [Convert]::ToBase64String(
>>                 [Text.Encoding]::UTF8.GetBytes(
>>                     "${acrUsername}:${acrRefreshToken}"
>>                 )
>>             )
>>         }
>>     }
>> } | ConvertTo-Json -Depth 10 -Compress
PS D:\POC> $secret = @{
>>     apiVersion = "v1"
>>     kind = "Secret"
>>     metadata = @{
>>         name = "acr-pull-secret"
>>         namespace = $namespace
>>     }
>>     type = "kubernetes.io/dockerconfigjson"
>>     stringData = @{
>>         ".dockerconfigjson" = $dockerConfig
>>     }
>> }
PS D:\POC> $secret |
>>     ConvertTo-Json -Depth 10 |
>>     kubectl apply --server-side -f -
PS D:\POC> kubectl get secret acr-pull-secret -n $namespace
NAME              TYPE                             DATA   AGE
acr-pull-secret   kubernetes.io/dockerconfigjson   1      10s

```
程式碼十三　將Secret 準備好

#### 實驗四：Pull Image and Deployment

讀者可以參考到 `\kebernetes\deployment.yaml` ，程式碼十四載明了，其docker image 來源為 `acrargocdzsj5niyfgspmw.azurecr.io/hello-api:474b18ca`。這路徑為筆者在Azure Cloud 中的 ACR 路徑，也已經包含了 **application** 名稱與 **tag**。另外也能注意到 `acr-pull-secret` 依然也有被指定，但這位置僅存短效期的**refresh token**，並不是一個長效期不會過期的憑證。

```yaml

apiVersion: apps/v1
kind: Deployment
...中間省略...
    spec:
      automountServiceAccountToken: false
      imagePullSecrets:
        - name: acr-pull-secret
      containers:
        - name: hello-api
          image: acrargocdzsj5niyfgspmw.azurecr.io/hello-api:474b18ca
          imagePullPolicy: Always
```
程式碼十四　Deployment 的片段

```powershell
PS D:\kubernetes> kubectl apply -f deployment.yaml
deployment.apps/hello-api created
PS D:\kubernetes> kubectl get events -n $namespace `
>>     --sort-by=.metadata.creationTimestamp
LAST SEEN   TYPE     REASON              OBJECT                            MESSAGE
37s         Normal   Scheduled           pod/hello-api-7969c4f685-wxx58    Successfully assigned acr-wif-lab/hello-api-7969c4f685-wxx58 to ip-192-168-43-8.ec2.internal
37s         Normal   Pulling             pod/hello-api-7969c4f685-wxx58    Pulling image "acrargocdzsj5niyfgspmw.azurecr.io/hello-api:474b18ca"
37s         Normal   SuccessfulCreate    replicaset/hello-api-7969c4f685   Created pod: hello-api-7969c4f685-wxx58
37s         Normal   ScalingReplicaSet   deployment/hello-api              Scaled up replica set hello-api-7969c4f685 from 0 to 1
6s          Normal   Pulled              pod/hello-api-7969c4f685-wxx58    Successfully pulled image "acrargocdzsj5niyfgspmw.azurecr.io/hello-api:474b18ca" in 30.573s (30.573s including waiting). Image size: 103991881 bytes.
6s          Normal   Created             pod/hello-api-7969c4f685-wxx58    Container created
6s          Normal   Started             pod/hello-api-7969c4f685-wxx58    Container started
PS D:\kubernetes> kubectl get pods -n $namespace -w
NAME                         READY   STATUS    RESTARTS   AGE
hello-api-7969c4f685-wxx58   1/1     Running   0          44s
```
程式碼十五　Apply 成功與相關訊息

從程式碼十五中可以確認，Pull image 的動作成功，這表示EKS的 kublet 可以從 Azure 的ACR 經過認證後，成功的將Image Pull 到EKS 內部使用，實驗成功。

### 完整的 Token Exchange Sequence Diagram

現在有AI 協助的下，可以在討論後很輕易的產出`Sequence Diagram`，這是一個確認每個流程與角色的利器，讀者如果已經被弄得頭昏眼花，可以仔細看看圖四，並與前面每個動作對照。

圖四刻意不加入 ESO，呈現這次已經實際驗證成功的原生機制，並將 WIF、Registry Authentication、Image Pull 三個階段分開。

為了讓圖容易閱讀，這裡將 Kubernetes 公開的 OIDC Discovery/JWKS Endpoint 歸在 EKS 一側，也將 Kubelet 與 Container Runtime 合併為一個參與者。實際上 Entra ID 可以快取 JWKS，不一定每次交換 Token 都重新下載；Registry Client 也可能重用已取得的 Access Token。

另外，這張圖是完整的 Image Pull 路徑，沒有把手動呼叫 /oauth2/token 並驗證 Manifest HTTP 200 的額外測試畫進去，因為那是用於隔離問題的驗證步驟，而不是正式 Image Pull 必須由使用者執行的動作。

```mermaid
sequenceDiagram
    autonumber

    participant C as Client / PowerShell
    participant K as EKS API Server
    participant E as Microsoft Entra ID
    participant A as ACR Token Service
    participant S as Kubernetes Secret
    participant R as Kubelet / Container Runtime
    participant D as ACR Registry API

    rect rgb(255, 243, 224)
        Note over C,E: Phase 1 - Workload Identity Federation
        C->>K: TokenRequest API
        Note over C,K: Service Account + Audience
        K-->>C: ① Kubernetes Service Account JWT
        C->>E: POST /oauth2/v2.0/token
        Note over C,E: client_id + client_assertion + scope
        E->>K: Retrieve OIDC Discovery / JWKS
        K-->>E: Public signing keys
        E->>E: Validate signature, issuer, subject, audience
        E->>E: Match Federated Identity Credential
        E-->>C: ② Entra Access Token
    end

    rect rgb(227, 242, 253)
        Note over C,A: Phase 2 - ACR Authentication
        C->>A: POST /oauth2/exchange
        Note over C,A: Entra Access Token
        A->>A: Validate Entra Token
        A-->>C: ③ ACR Refresh Token
        C->>S: Create imagePullSecret
        Note over C,S: Docker Registry credentials
    end

    rect rgb(232, 245, 233)
        Note over S,D: Phase 3 - Image Pull
        R->>S: Obtain Registry credentials
        S-->>R: ACR Refresh Token
        R->>D: Request Image Manifest
        D-->>R: 401 Bearer Authentication Challenge
        R->>A: Request repository-scoped token
        Note over R,A: Refresh Token + repository:hello-api:pull
        A->>A: Evaluate resource permissions
        A-->>R: ④ ACR Access Token
        R->>D: Request Manifest with Bearer Token
        D-->>R: Image Manifest
        R->>D: Download Image Layers
        D-->>R: Image Layers
        R->>R: Start Container
    end
```
圖四　Sequence Diagram

從上面的實驗中可以注意到**無密碼化（Passwordless）並不代表沒有憑證（Credentialless）**。

本次實驗仍然存在 Kubernetes Secret，也存在需要被妥善保護的 Token。但我們不再需要預先建立、分發及維護長效的靜態密碼，而是透過身分信任動態取得短效憑證。

探索到這裡為止，讀者應該可以理解從 `EKS` 的 `WIF` 是如何與 Azure EntraID 取得 `UAMI` 的身分，並對有權限的 `ACR` 進行映像檔拉取的動作。這表示在跨雲認證授權方面的問題被解決了。接下來則是另一個層面的問題了，因為手動存入K8S Secret 的 refresh token 是短效期的憑證，過期後就需要重新取用一次。

最後整理一張在這系列中，所接觸到的所有憑證的整理表(表一)，接下來就是要探索，使用 `External Secrets Operator` 來協助持續更新這個憑證。

| Token              | 核發者   | 使用對象               | 用途                |
| ------------------ | -------- | ---------------------- | ------------------- |
| Kubernetes SA JWT  | EKS      | Entra ID               | 證明外部身分        |
| Entra Access Token | Entra ID | ACR Token Service      | 證明 Azure 身分     |
| ACR Refresh Token  | ACR      | Registry Token Service | 取得資源存取憑證    |
| ACR Access Token   | ACR      | Registry API           | 存取指定 Repository |

表一　四種 Token 的責任

## 第二階段：External Secrets Operator 的持續更新


![alt text](5.png)
_圖五　ESO 跨雲認證全局_

前一階段談到了，跨雲認證以及手動取得ACR 的refresh token的可行性，並也完成了Pull Image 的任務。但實務上不可能永遠依賴手工作業，若要將前階段的程序撰寫成一個 cronjob 也未嘗不可，但始終多了一段需要自行維護的任務。經內部與同事討論後，未來跨雲取得 Azure Keyvault 的需求依然存在，因此未來將會導入 External Secrets Operator (ESO)也勢在必行。因此**此階段任務將透過 ESO，利用 Workload Identity Federation 自動取得並持續更新 ACR Refresh Token，並將其存放至 Kubernetes Secret，供 Container Runtime 在拉取映像檔時交換所需的 ACR Access Token，讓跨雲認證與短效憑證更新的作業能夠自動化且持續運行。**

### 什麼是 External Secrets Operator（ESO）？

External Secrets Operator（ESO） 是一個開源的 Kubernetes Operator，主要用於整合外部機密管理服務，例如 Azure Key Vault、AWS Secrets Manager、HashiCorp Vault 等，並將外部機密資訊自動同步至 Kubernetes Secret。

ESO 透過自訂資源（Custom Resource Definition，CRD）擴充 Kubernetes 的能力，使用者可以透過 SecretStore 或 ClusterSecretStore 宣告外部機密的來源與認證方式，再透過 ExternalSecret 定義欲取得的機密資訊、更新週期及產出的 Secret 格式。ESO Controller 則透過持續協調（Reconciliation）的機制，維護 Secret 的期望狀態，降低人工管理與憑證輪替的成本。

除了同步既有的機密資訊，ESO 也提供 Generator（產生器） 機制，能夠動態產生密碼、短效期 Token 等憑證。其中，ACRAccessToken Generator 支援透過 Workload Identity 進行身分認證，取得 Azure Container Registry 的 Refresh Token 或 Access Token，並依照指定週期重新產生憑證。這也正是本次實驗將使用的核心能力，藉此實現跨雲認證憑證的自動化更新。

### 前置作業

#### UAMI 的更新

第一階段的實驗結束後，筆者為了節省費用，將前一個階段 EKS 移除。第二階段的一開始，就是將EKS 重新建立回來，因此有一些前置作業要再做一次。首先要將 EKS 新的OIDC Issuer 查詢後，更新至前一階段的UAMI WIF 中。

```powershell
PS D:\POC> $issuer = aws eks describe-cluster `
>>         --name eks-azure-wif-lab `
>>         --region us-east-1 `
>>         --query "cluster.identity.oidc.issuer" `
>>         --output text
PS D:\POC> $issuer
https://oidc.eks.us-east-1.amazonaws.com/id/71334AE83A355ADC1B0DC57AEFF2A833
PS D:\POC> $subscriptionId = "51befb95-fb06-4561-ad1e-1b867e7791c2"
PS D:\POC> $resourceGroup = "rg-argocd-lab"
PS D:\POC> az deployment group create `
>>         --resource-group $resourceGroup `
>>         --parameters main.bicepparam
```
程式碼十六　重建基礎設施與更新 UAMI WIF


![alt text](6.png)
圖六　UAMI 更新後的 Issuer

從圖六可以看出，新建立的EKS 的OIDC 節點已經被更新到UAMI 的WIF中，這表示跨雲的聯盟認證初步已經設定完成，接下來就是實驗ESO。

#### Namespace 與 ServiceAccount 的重建

Namespace 與 ServiceAccount 也需要先重新建立，Service Account 與前一個階段不同的是，增加兩個 Annotation，讓 ESO 知道要交換哪個 Azure UAMI 身分(範例檔案 \kubernetes\namespace-service-account-ESO.yaml)。

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: acr-wif-lab
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sa-acr-pull
  namespace: acr-wif-lab
  annotations:
    azure.workload.identity/client-id: "<UAMI Client ID>"  #本次新增
    azure.workload.identity/tenant-id: "<Azure Tenant ID>" #本次新增
automountServiceAccountToken: false
```
程式碼十七　新增兩項 annotations

```powershell
PS D:\POC\kubernetes> kubectl apply -f .\namespace-service-account-ESO.yaml
namespace/acr-wif-lab created
serviceaccount/sa-acr-pull created
```
程式碼十八　重建Namespace 與 ServiceAccount

### 安裝 ESO 

在基礎環境復原後，接下來準備安裝ESO，筆者在這使用 helm upgrade --install，而不是 helm install，讓同一份 Script 可以重複執行，也可以用來更新版本。

```yaml
installCRDs: true
replicaCount: 1
leaderElect: false
```
程式碼十九　Helm安裝參數

```powershell
PS D:\POC\eso> $esoVersion = "2.15.0"
PS D:\POC\eso> helm repo add external-secrets https://charts.external-secrets.io
"external-secrets" has been added to your repositories
PS D:\POC\eso> helm repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "external-secrets" chart repository
...Successfully got an update from the "argo" chart repository
Update Complete. ⎈Happy Helming!⎈
PS D:\POC\eso> helm upgrade --install external-secrets `
>>     external-secrets/external-secrets `
>>     --namespace external-secrets `
>>     --create-namespace `
>>     --version $esoVersion `
>>     --values "./values.yaml" `
>>     --wait `
>>     --timeout 5m
Release "external-secrets" does not exist. Installing it now.
NAME: external-secrets
LAST DEPLOYED: Sun Nov 29 20:38:32 2026
NAMESPACE: external-secrets
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
external-secrets has been deployed successfully in namespace external-secrets!

In order to begin using ExternalSecrets, you will need to set up a SecretStore
or ClusterSecretStore resource (for example, by creating a 'vault' SecretStore).

More information on the different types of SecretStores and how to configure them
can be found in our Github: https://github.com/external-secrets/external-secrets

PS D:\POC\eso> kubectl get pods -n external-secrets
NAME                                                READY   STATUS    RESTARTS   AGE
external-secrets-68c5b95f44-stq2f                   1/1     Running   0          2m59s
external-secrets-cert-controller-5c986cfd69-w7bqb   1/1     Running   0          2m59s
external-secrets-webhook-74f5789fdc-x2b2r           1/1     Running   0          2m59s
```
程式碼二十　安裝ESO(參考`/eso/install.ps1`)

程式碼二十顯示，ESO 已經安裝完成。

### 新增與建立 acr-token-generator.yaml

這個物件非常有趣，它就是第一階段花了許多篇幅研究的 Token Exchange 流程的封裝。在 ESO 中將筆者前一階段的實作用一個 `ACRAccessToken`類型就簡單做完了。這樣就不需要自己實踐cronjob 來完成那一連串的交換工作。

另外，這段刻意不設定 spec.scope，因此 Generator 產出的是 ACR Refresh Token。


> 註一：檔案請參考 /POC/kubernetes/acr-token-generator.yaml
> 註二：本次使用 Generator 動態產生憑證，因此不需要建立 SecretStore 或 ClusterSecretStore，即使 Helm 安裝完成的提示訊息有提到它們。


```yaml
apiVersion: generators.external-secrets.io/v1alpha1
kind: ACRAccessToken
metadata:
  name: acr-token-generator
  namespace: acr-wif-lab
spec:
  tenantId: "b16b177a-45d8-4d3b-86a7-57c660a4b5f4"
  registry: acrargocdzsj5niyfgspmw.azurecr.io
  auth:
    workloadIdentity:
      serviceAccountRef:
        name: sa-acr-pull
        audiences:
          - api://AzureADTokenExchange
```
程式碼二十一　ACRAccessToken：acr-token-generator

```powershell
PS D:\kubernetes> kubectl apply -f .\acr-token-generator.yaml
acraccesstoken.generators.external-secrets.io/acr-token-generator created
```
程式碼二十二　建立 acr-token-generator

### 新增與建立 external-secret.yaml

第一階段中，筆者透過了指令的方式，將`ACR` 的 refresh token 存放於 secret 中。在引入 external secret 後，就不需要再自行將值放置至 secret 中，external 將會根據設定的時間區間，定時的去 ACR 中取得新的 refresh token。

> 註：檔案請參考 /POC/kubernetes/external-secret.yaml

{% raw %}
```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: acr-pull-secret
  namespace: acr-wif-lab
spec:
  refreshPolicy: Periodic
  refreshInterval: 5m

  target:
    name: acr-pull-secret
    creationPolicy: Owner
    template:
      engineVersion: v2
      type: kubernetes.io/dockerconfigjson
      data:
        .dockerconfigjson: |
          {
            "auths": {
              "acrargocdzsj5niyfgspmw.azurecr.io": {
                "username": "{{ .username }}",
                "password": "{{ .password }}"
              }
            }
          }

  dataFrom:
    - sourceRef:
        generatorRef:
          apiVersion: generators.external-secrets.io/v1alpha1
          kind: ACRAccessToken
          name: acr-token-generator
```
{% endraw %}

程式碼二十三　ExternalSecret：acr-pull-secret

```powershell
PS D:\POC\kubernetes> kubectl apply -f .\external-secret.yaml
externalsecret.external-secrets.io/acr-pull-secret created
PS D:\POC\kubernetes> kubectl get externalsecret -n acr-wif-lab
NAME              STORETYPE   STORE   REFRESH INTERVAL   STATUS         READY   LAST SYNC
acr-pull-secret                       5m                 SecretSynced   True    2m52s
```
程式碼二十四　建立 acr-pull-secret

程式碼二十三中，可以看到筆者設定的區間為 5 分鐘重新取得一次。這是為了在這次的 POC 中可以容易觀察到結果，實務上筆者尚未確認應該要調整為多少才是最佳實踐，但可以從 ACR refresh token 看到，從發出到過期大概是 195 分鐘，因此在這個區間內應該都可以讓 image pull 的行為正常運行。

更新週期的設定，需要考量 Token 有效期限、更新失敗的容錯空間、外部服務的可用性，以及大量 Token Exchange 可能造成的 API Throttling（HTTP 429）問題。此外，重新取得 Token 並不代表先前核發的 Token 立即失效，因此憑證的有效期限與更新週期應分開考量。

### 確認 ESO 取得的確實是 ACR Refresh Token

```powershell
$secret = kubectl get secret acr-pull-secret `
    -n $namespace -o json | ConvertFrom-Json

$dockerConfig = [Text.Encoding]::UTF8.GetString(
    [Convert]::FromBase64String(
        $secret.data.'.dockerconfigjson'
    )
) | ConvertFrom-Json

$acrServer = "acrargocdzsj5niyfgspmw.azurecr.io"

$acrRefreshToken = $dockerConfig.auths.$acrServer.password

```
程式碼二十五　取得 acrRefreshToken

在 external-secret 以及 ACRAccessToken 都建立好後，筆者透過程式碼二十五的範例，確認了 ESO 內的 refresh token 的確有被取回。

```json
{
  "jti": "c0df10ff-9807-4fee-b6f8-756cd10fea4b",
  "nbf": 1795956973, // Sun Nov 29 2026 20:56:13 GMT+08
  "exp": 1795968673, // Mon Nov 30 2026 00:11:13 GMT+08
  "iat": 1795956973, // Sun Nov 29 2026 20:56:13 GMT+08
  "iss": "Azure Container Registry",
  "aud": "acrargocdzsj5niyfgspmw.azurecr.io",
  "version": "1.0",
  "grant_type": "refresh_token",
}

{
  "jti": "808ecde9-338b-4245-b347-37e78cfea816",
  "nbf": 1795957272, // Sun Nov 29 2026 21:01:12 GMT+08
  "exp": 1795968972, // Mon Nov 30 2026 00:16:12 GMT+08
  "iat": 1795957272, // Sun Nov 29 2026 21:01:12 GMT+08
  "iss": "Azure Container Registry",
  "aud": "acrargocdzsj5niyfgspmw.azurecr.io",
  "grant_type": "refresh_token",
}
```
程式碼二十六　兩次refresh token 的payload

從程式碼二十六中，可以觀察到兩次取得的 Refresh Token，其 `jti`（JWT ID）、`iat`（Issued At）以及 `exp`（Expiration Time）皆有所不同。兩次 Token 的簽發時間相隔約五分鐘，符合前面在 ExternalSecret 中所設定的 `refreshInterval: 5m`，且兩次 Token 的有效期限皆為 195 分鐘。

這證實了 ESO 不僅能夠透過 Workload Identity Federation 完成跨雲認證及 Token Exchange，也能夠根據設定的更新週期，重新取得 ACR Refresh Token 並更新 Kubernetes Secret。至此，第一階段需要透過人工執行的一連串 Token 交換作業，已經由 ESO 接手並自動化完成。

接下來則是最後一項驗證：由 ESO 所產生及維護的 Secret，是否能夠正常提供給 Container Runtime 使用，完成映像檔的拉取。

### 佈署 deployment

```powershell
PS D:\POC\kubernetes> kubectl apply -f deployment.yaml
deployment.apps/hello-api created
PS D:\POC\kubernetes>
PS D:\POC\kubernetes> kubectl rollout status deployment/hello-api `
>>     -n $namespace `
>>     --timeout=120s
Waiting for deployment "hello-api" rollout to finish: 0 of 1 updated replicas are available...
deployment "hello-api" successfully rolled out
PS D:\POC\kubernetes>
PS D:\POC\kubernetes> kubectl get pods -n $namespace
NAME                         READY   STATUS    RESTARTS   AGE
hello-api-7969c4f685-ww7ph   1/1     Running   0          24s
PS D:\POC\kubernetes>
PS D:\POC\kubernetes> kubectl get events -n $namespace `
>>     --sort-by=.metadata.creationTimestamp
LAST SEEN   TYPE     REASON              OBJECT                            MESSAGE
23m         Normal   Created             externalsecret/acr-pull-secret    secret created
3m4s        Normal   Updated             externalsecret/acr-pull-secret    secret updated
28s         Normal   Scheduled           pod/hello-api-7969c4f685-ww7ph    Successfully assigned acr-wif-lab/hello-api-7969c4f685-ww7ph to ip-192-168-32-95.ec2.internal
28s         Normal   Pulling             pod/hello-api-7969c4f685-ww7ph    Pulling image "acrargocdzsj5niyfgspmw.azurecr.io/hello-api:474b18ca"
28s         Normal   SuccessfulCreate    replicaset/hello-api-7969c4f685   Created pod: hello-api-7969c4f685-ww7ph
28s         Normal   ScalingReplicaSet   deployment/hello-api              Scaled up replica set hello-api-7969c4f685 from 0 to 1
6s          Normal   Pulled              pod/hello-api-7969c4f685-ww7ph    Successfully pulled image "acrargocdzsj5niyfgspmw.azurecr.io/hello-api:474b18ca" in 21.473s (21.473s including waiting). Image size: 103991881 bytes.
6s          Normal   Created             pod/hello-api-7969c4f685-ww7ph    Container created
6s          Normal   Started             pod/hello-api-7969c4f685-ww7ph    Container started
```
程式碼二十七　成功佈署

從程式碼二十七的 Kubernetes Events 中，可以觀察到 ExternalSecret 已經成功建立並更新 Secret（`secret created` 與 `secret updated`）。接著，在 Deployment 建立後，也能看到 `Pulling`、`Pulled`、`Created` 以及 `Started` 等事件，最終 Pod 也順利進入 Running 狀態。

值得注意的是，筆者在第二階段並未修改第一階段所使用的 `deployment.yaml`。對於應用程式而言，所依賴的仍然是相同的 `imagePullSecret`，唯一的差異在於背後憑證的取得與維護方式，已經從人工操作轉變為由 ESO 自動管理。

至此，第二階段的實驗成功，證實了透過 EKS 的 OIDC 機制、Microsoft Entra ID 的 Workload Identity Federation，以及 ESO 所提供的 ACRAccessToken Generator，可以在不依賴長效靜態密碼的前提下，建立一套能夠持續更新短效憑證的跨雲映像檔拉取機制。

## 結語

這次的探索，起源於平台團隊在規劃跨雲容器運行環境時所面臨的架構取捨。原先筆者需要在引入另一座 Container Registry 所帶來的管理成本，以及跨雲機密資訊管理的複雜度之間做出選擇，最終透過 Workload Identity Federation 與 External Secrets Operator 的搭配，找到了一條不同的路徑。

第一階段的實驗，證實了 AWS EKS 與 Microsoft Entra ID 之間建立身分信任的可行性，並逐步拆解了從 Kubernetes Service Account JWT 到 ACR Access Token 的完整交換過程。第二階段則透過 ESO，將原本需要人工執行的憑證交換作業自動化，並驗證了短效憑證的持續更新，以及映像檔拉取的可行性。

值得一提的是，**無密碼化（Passwordless）並不代表不存在憑證，而是不再依賴預先建立、分發與維護的長效靜態密碼。** 透過建立身分之間的信任關係，讓系統在需要時取得相應的短效憑證，才是這次探索的核心價值。

從平台工程的角度來看，筆者更在意的是，這些複雜的跨雲認證機制，最終是否能夠被封裝成平台的共用能力。開發者不需要理解背後四種 Token 的交換過程，也不需要自行處理憑證的到期與輪替，就能在 AKS 與 EKS 之間取得一致的映像檔交付體驗。

當然，從 POC 走向正式環境，仍有權限邊界、憑證更新失敗的容錯機制、長時間運行的可靠性，以及 ESO 本身的生命週期管理等議題需要持續探索。

對筆者而言，技術探索的價值並不僅止於證明一件事情做得到，而是透過理解技術背後的運作原理，讓團隊在面對架構取捨時，能夠擁有更多選擇。

**將複雜度留在平台，將簡單且安全的使用體驗交付給開發者，才是筆者認為平台工程值得持續努力的方向。**

---
title: "Passwordless Image Pulls from Azure Container Registry on Amazon EKS Using Workload Identity Federation"
description: "Understanding the token exchange flow and automating credential rotation with External Secrets Operator."
date: 2026-12-03 17:00:00 +0800
categories: [Blogging]
tags: [EKS, WIF, ACR, OIDC, UAMI, ESO]
lang: en
permalink: /posts/EKSWIFACR-EN/
media_subpath: /assets/img/posts/2026-11-30-EKSWIFACR/
mermaid: true
---

> This article was originally published in [Traditional Chinese (繁體中文)](/posts/EKSWIFACR/).

*Understanding the Token Exchange Flow and Automating Credential Rotation with External Secrets Operator*

Passwordless service authentication for applications and systems is getting more attention in the age of AI. However quickly AI helps us ship code, engineers still need to understand how to manage the secrets that connect their systems to external dependencies, including database credentials and API keys.

Cloud infrastructure and platform teams face similar questions about authentication and authorization between infrastructure components. These decisions belong early in the architecture process so the runtime environment can offer the necessary capabilities when it reaches development teams. Ideally, developers have a consistent, secure, and compliant experience from the planning stage onward.

This project began with an architectural trade-off we faced while designing a shared internal platform. Here was our starting point.

1. All application source code is hosted in Azure DevOps Services.
2. For each Azure DevOps project, we had already provisioned a standard Azure Container Registry and a service connection authorized through a project-specific user-assigned managed identity (UAMI). Development teams could already push the images built from their code to a managed registry.
3. The platform team was preparing a central project where development teams could manage deployment changes through GitOps, Argo CD, and Helm charts.
4. We planned to offer two Kubernetes environments as part of the same developer platform, `Azure Kubernetes Service` and `Amazon Elastic Kubernetes Service`.
5. `Azure Kubernetes Service` could already pull images from multiple Azure container registries using the UAMI assigned to the kubelet. That arrangement was passwordless and operated at a relatively coarse level of granularity.

On `Amazon Elastic Kubernetes Service`, we were weighing two options.

- `Amazon Elastic Kubernetes Service`
  - 🤔 `imagePullSecrets` (higher architectural complexity). This is the most common approach, but it raises questions about centralized credential management, expiration, and rotation. We might need AWS Secrets Manager or Azure Key Vault with an `ExternalSecret`, and the secrets service would still need a way to authenticate across clouds.
  - 🤔 `ECR` (higher operational complexity). We could periodically synchronize images from ACR to Amazon Elastic Container Registry (ECR) and use the EKS node IAM role for image pulls on EC2-backed nodes, without distributing static registry passwords. Operating another registry would bring its own identity and access governance considerations involving the AWS team.

![alt text](1.png)
_Figure 1. Trade off_

As I looked into alternatives, I found that `Amazon Elastic Kubernetes Service` exposes native capabilities that support workload identity federation. The federated trust can be scoped to a specific Kubernetes service account within a namespace through a federated identity credential configured on the Azure identity. I decided to test that approach.

## Phase 1 — Establishing Trust Across Clouds

I wanted to see whether I could use a service account JWT issued by Amazon EKS to obtain a Microsoft Entra access token for an Azure user-assigned managed identity through workload identity federation. I could then exchange it for a short-lived Azure Container Registry credential that the EKS container runtime could use to pull images.

The sample code and configuration files for this experiment are in the [GitHub example repository](https://github.com/samnchiu/EKSWIFACR).

> **Note on the experimental evidence:** I conducted the full token exchange and image pull workflow as a single end-to-end experiment. When writing this article, I reorganized the experimental material to explain the individual stages of authentication and token exchange in a logical sequence, rather than reproduce the experiment in chronological order. As a result, the issuance timestamps in Listings 5, 10, and 12 do not follow the sequence in which the tokens are introduced here. The payloads illustrate the individual token types observed during the experiment and should not be interpreted as a timestamp-correlated trace of a single token exchange. All original claim values have been preserved.

I’ll use the following abbreviations throughout the article.

- `Amazon Elastic Kubernetes Service` (**EKS**)
- `Azure Kubernetes Service` (**AKS**)
- `User-assigned managed identity` (**UAMI**)
- `Azure Container Registry` (**ACR**)
- `Workload identity federation` (**WIF**)

### How EKS Supports Workload Identity Federation

**I ran these commands in PowerShell (`pwsh`). I had already signed in with `aws login` and configured `kubectl` to access the EKS cluster. The walkthrough starts with those prerequisites in place.**

> https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html
>
> Amazon EKS hosts a **public OIDC discovery endpoint** for each cluster that contains the signing keys for the ProjectedServiceAccountToken JSON web tokens so external systems, such as IAM, can validate and accept the OIDC tokens that are issued by Kubernetes.

Each EKS cluster exposes a public OIDC discovery endpoint that an external identity provider can use to validate Kubernetes service account JWTs. In principle, I could present a JWT issued by EKS and supply the client ID of a UAMI configured in Azure to obtain an access token from Microsoft Entra ID. If I could establish an identity across the two clouds, the authentication tasks that followed would be easier to handle.

#### Prerequisites — Create the EKS Namespace and ServiceAccount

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
Listing 1. Namespace and ServiceAccount manifests

```powershell
PS D:\kubernetes> kubectl apply -f .\namespace-service-account.yaml
namespace/acr-wif-lab created
serviceaccount/sa-acr-pull created
```
Listing 2. Creating the namespace and service account

Before starting the experiment, I created the namespace and service account. The manifest is `kubernetes/namespace-service-account.yaml`.

#### Experiment 1 — Obtain an EKS Service Account JWT

First, I looked up the EKS cluster’s public OIDC issuer URL.

```powershell
PS D:\POC> $issuer = aws eks describe-cluster `
>>     --name eks-azure-wif-lab `
>>     --region us-east-1 `
>>     --query "cluster.identity.oidc.issuer" `
>>     --output text
PS D:\POC> $issuer
https://oidc.eks.us-east-1.amazonaws.com/id/C0220F4B83977C3BECD67D4486824378
```
Listing 3. Looking up the EKS OIDC issuer

The value to record is `https://oidc.eks.us-east-1.amazonaws.com/id/C0220F4B83977C3BECD67D4486824378`. This is the OIDC issuer for the EKS cluster I created for the proof of concept (PoC). I used it to check the JWT’s issuer and later to configure the federated identity credential for the Azure `UAMI`.

```powershell
PS D:\POC> $namespace = "acr-wif-lab"
PS D:\POC> $serviceAccount = "sa-acr-pull"
PS D:\POC> $audience = "api://AzureADTokenExchange"
PS D:\POC> $k8sToken = kubectl create token $serviceAccount `
>>     --namespace $namespace `
>>     --audience $audience `
>>     --duration 10m
```
Listing 4. Requesting a short-lived JWT from EKS

Listing 4 requests a short-lived EKS JWT. I checked its payload first.

```jsonc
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
Listing 5. EKS service account JWT payload

I verified three things in the payload.

1. The difference between **exp** (expiration time) and **iat** (issued at) is 10 minutes, as requested.
2. **iss** (issuer) matches the cluster’s OIDC issuer.
3. **aud**, **namespace**, and **serviceaccount** match the expected values.

I had now obtained the type of JWT described in the AWS documentation, which gave me the first piece of the **WIF** flow. The next question was whether Microsoft Entra ID could use the public OIDC discovery endpoint to verify the token during the exchange.

To test the exchange with Microsoft Entra ID, I had to set up the Azure identity first.

#### Experiment 2 — Create the UAMI and Configure Federation

Before calling Microsoft Entra ID, I needed a UAMI. I usually use Microsoft’s Bicep for infrastructure as code (IaC), so I used `main.bicep` and `main.bicepparam` in the `/azure` directory. The excerpts below show the relevant configuration and the Azure resources it produced.

```bicep
using './main.bicep'  // Reference the main Bicep file
param uamiName = 'uami-eks-acrpull-lab' // UAMI name
param federatedCredentialName = 'fic-eks-acrpull-lab' // Federated identity credential name
param oidcIssuer = 'https://oidc.eks.us-east-1.amazonaws.com/id/C0220F4B83977C3BECD67D4486824378'  // Issuer
param kubernetesNamespace = 'acr-wif-lab'  // Namespace
param kubernetesServiceAccountName = 'sa-acr-pull'  // ServiceAccount
```
Listing 6. Excerpt from the Bicep parameter file

Listing 6 shows part of the `bicepparam` file. The parameter file supplies values, while the `.bicep` file defines the resources and their dependencies. This makes it possible to reuse a resource definition for multiple deployments. A cloud team provisioning many similar resources can prepare the Bicep file once, agree on the parameters for each request, and deploy from the corresponding parameter file.

```bicep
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
Listing 7. Excerpt from the main Bicep file

I already had an `ACR` instance in the `rg-argocd-lab` resource group in my subscription. As part of creating the `UAMI`, I assigned it the `AcrPull` role at resource group scope. The deployment command specifies the resource group.

This role assignment assumes the registry uses the **RBAC Registry Permissions** mode. For a registry using **RBAC Registry + ABAC Repository Permissions**, use the appropriate repository data-plane role, such as `Container Registry Repository Reader`, with an ABAC condition if repository-level isolation is required. The resource-group assignment in this PoC is broader than a registry-level assignment; a production implementation should grant only the access needed. See [ACR role assignments and permission modes](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-built-in-roles-overview).

```powershell
PS D:\POC> $subscriptionId = "51befb95-fb06-4561-ad1e-1b867e7791c2"
PS D:\POC> $resourceGroup = "rg-argocd-lab"
PS D:\POC\azure> az deployment group create `
>>                 --resource-group $resourceGroup `
>>                 --parameters main.bicepparam
```
Listing 8. Deploying the UAMI and assigning the pull role

For reproducibility, select the intended subscription with `az account set --subscription $subscriptionId` before running the deployment, or pass `--subscription $subscriptionId` to the deployment command. Defining a PowerShell variable alone does not select the Azure CLI subscription. Ensure that the Bicep definition configures the federated credential with the exact EKS OIDC issuer, the subject `system:serviceaccount:acr-wif-lab:sa-acr-pull`, and the audience `api://AzureADTokenExchange`.

Once the deployment completed, the Azure resources were ready.

> The UAMI client ID is `c727e619-0c58-4da6-aa79-aa0d03e0f579`.

![alt text](2.png)
_Figure 2. Federated identity credential for the UAMI_

![alt text](3.png)
_Figure 3. `AcrPull` role assignment for the UAMI_

#### Experiment 3 — Exchange the EKS JWT for Registry Credentials

With the `EKS` JWT, Azure `UAMI`, and `ACR` registry in place, I could start the series of token exchanges. We’re getting into the weeds here. If you’re trying to fall asleep early, this section might help.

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
>>              client_assertion = $k8sToken   # Use the k8sToken obtained in Listing 4
>>          }
PS D:\POC>
PS D:\POC> $entraAccessToken = $entraResponse.access_token
```
Listing 9. Exchanging the EKS JWT for a Microsoft Entra access token

```jsonc
{
  "aud": "https://containerregistry.azure.net",
  "iss": "https://sts.windows.net/b16b177a-45d8-4d3b-86a7-57c660a4b5f4/",
  "iat": 1795766905, // Fri Nov 27 2026 16:08:25 GMT+08
  "nbf": 1795766905, // Fri Nov 27 2026 16:08:25 GMT+08
  "exp": 1795853605, // Sat Nov 28 2026 16:13:25 GMT+08
  "appid": "c727e619-0c58-4da6-aa79-aa0d03e0f579",
}
``` 
Listing 10. Partial payload of `entraAccessToken`

Listings 9 and 10 show that I successfully exchanged the JWT issued by `EKS` for an access token issued by Microsoft Entra ID. That demonstrated that cross-cloud federation between `AWS` and `Azure` was feasible. At this point I had an Entra-issued credential for the Azure identity. Pulling an image from `ACR` required another exchange, this time with the registry. The `aud` claim identifies the intended audience of the access token, which in this case is `https://containerregistry.azure.net`. Token validation and resource authorization are separate processes. The recipient must reject a token whose audience does not match its expected audience. Once the token is validated, the resource evaluates whether the authenticated identity has the required permissions. An audience mismatch is therefore not the same as an authorization failure. See the [Microsoft identity platform access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference).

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
Listing 11. Obtaining an ACR refresh token

```jsonc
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
Listing 12. Partial payload of the ACR refresh token

Listings 11 and 12 show that I obtained the ACR refresh token. The next step was to put it into the Secret referenced by `imagePullSecrets`. When Docker or the Kubernetes container runtime needs to pull an image, it uses this registry credential to obtain the corresponding access token.

> According to the Azure Container Registry documentation, a registry client can use an ACR refresh token to obtain an ACR access token scoped to the repository and action it needs, then pull the image.
> 
> The kubelet passes the registry credentials to the container runtime. The runtime and the registry handle the authentication flow, including the token exchange.
> Reference https://azure.github.io/acr/AAD-OAuth.html#authenticating-to-a-registry-with-azure-cli

Finally, I stored the `refresh_token` obtained in Listing 11 in a Kubernetes Secret for the Deployment I was about to apply.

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
Listing 13. Preparing the image pull Secret

#### Experiment 4 — Deploy the Workload and Pull the Image

See `kubernetes/deployment.yaml`. Listing 14 shows the image reference `acrargocdzsj5niyfgspmw.azurecr.io/hello-api:474b18ca`. It includes my ACR login server, the **repository** name, and the **tag**. The Deployment still references `acr-pull-secret`, which now holds a short-lived **refresh token** in place of a long-lived, non-expiring credential.

```yaml

apiVersion: apps/v1
kind: Deployment
...omitted...
    spec:
      automountServiceAccountToken: false
      imagePullSecrets:
        - name: acr-pull-secret
      containers:
        - name: hello-api
          image: acrargocdzsj5niyfgspmw.azurecr.io/hello-api:474b18ca
          imagePullPolicy: Always
```
Listing 14. Deployment manifest excerpt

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
Listing 15. Applying the Deployment and inspecting the resulting events

Listing 15 confirms that the image pull succeeded. The EKS kubelet and container runtime were able to authenticate to Azure Container Registry and pull the image for use in the cluster.

### End-to-End Token Exchange Sequence

With AI assistance, it’s easy to turn a discussion into a `sequence diagram`. A diagram helps check who does what at each step. If the exchanges are starting to blur together, follow Figure 4 alongside the steps above.

Figure 4 focuses on the flow I verified before introducing ESO. It breaks the flow into workload identity federation, registry authentication, and the image pull itself.

For readability, the diagram combines the kubelet and the container runtime into a single participant and represents the Kubernetes Secret as a logical participant. The EKS public OIDC discovery and JSON Web Key Set (JWKS) endpoints are shown separately from the Kubernetes API server, since Microsoft Entra ID uses those public endpoints to validate the external JWT rather than calling the TokenRequest API. Microsoft Entra ID can cache the JWKS, so it may reuse the keys across token exchanges. The registry client may also reuse an access token it already has.

The diagram shows the full image pull path. I left out a separate diagnostic test in which I called `/oauth2/token` manually and verified that the manifest request returned HTTP 200. That test helped isolate the issue. In the normal pull path, the client handles the exchange.

```mermaid
sequenceDiagram
    autonumber

    participant C as Client / PowerShell
    participant K as EKS API Server
    participant O as EKS OIDC / JWKS Endpoint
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
        E->>O: Retrieve OIDC Discovery / JWKS
        O-->>E: Public signing keys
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
_Figure 4. Token exchange and image pull sequence diagram_

The experiment illustrates an important distinction. **A passwordless flow can still use credentials.**

This experiment still uses a Kubernetes Secret, and the tokens it contains need to be protected. The trust relationship lets us obtain short-lived credentials on demand and removes the need to provision, distribute, and maintain long-lived static passwords.

At this point, I had used EKS and Microsoft Entra ID to federate into a `UAMI` and pull an image from an `ACR` registry that the identity was authorized to access. That resolved the cross-cloud authentication and authorization problem for the PoC. A separate operational problem remained. The refresh token I put into the Kubernetes Secret by hand would expire and need to be replaced.

Table 1 summarizes the credentials involved. My next step was to see whether `External Secrets Operator` could keep the registry credential up to date.

| Token              | Issuer   | Presented to           | Purpose                         |
| ------------------ | -------- | ---------------------- | ------------------------------- |
| Kubernetes SA JWT  | EKS      | Entra ID               | Prove the external identity     |
| Entra Access Token | Entra ID | ACR Token Service      | Prove the Azure identity        |
| ACR Refresh Token  | ACR      | Registry Token Service | Obtain a resource access token  |
| ACR Access Token   | ACR      | Registry API           | Access the specified repository |

Table 1. Roles of the four tokens

## Phase 2 — Automating Credential Refresh with External Secrets Operator


![alt text](5.png)
_Figure 5. End-to-end cross-cloud authentication flow with ESO_


In Phase 1, I verified that cross-cloud authentication worked, exchanged tokens by hand to get an ACR refresh token, and pulled the image. I could have put those steps in a Kubernetes CronJob, but that would leave us with another job to maintain. After talking it over with colleagues, we still expected to need cross-cloud access to Azure Key Vault, so we anticipated adopting External Secrets Operator (ESO) anyway. **In this phase, I used ESO with workload identity federation to obtain and refresh an ACR refresh token automatically and store it in a Kubernetes Secret. During image pulls, the container runtime could then exchange the refresh token for the ACR access token it needed. This automated both cross-cloud authentication and ongoing credential refresh.**

### What Is External Secrets Operator (ESO)?

External Secrets Operator (ESO) is an open-source Kubernetes operator that integrates with external secrets management services such as Azure Key Vault, AWS Secrets Manager, and HashiCorp Vault. It synchronizes values from those services into Kubernetes Secrets.

ESO extends Kubernetes with custom resource definitions (CRDs). A `SecretStore` or `ClusterSecretStore` declares the external secrets source and how to authenticate to it. An `ExternalSecret` specifies what to retrieve, how often to refresh it, and how to format the resulting Secret. The ESO controller continually reconciles the desired state of that Secret, reducing the work involved in managing and rotating credentials by hand.

ESO can also use generators to produce credentials on demand, including passwords and short-lived tokens. The `ACRAccessToken` generator can authenticate through workload identity and obtain an Azure Container Registry refresh token or access token. ESO can then regenerate the credential on a configured schedule. That was the capability I used to automate cross-cloud credential refresh.

### Prerequisites

#### Update the UAMI’s Federated Identity Credential

After Phase 1, I deleted the EKS cluster to save on costs. I recreated it at the start of Phase 2, which meant repeating some of the setup. First I looked up the new cluster’s OIDC issuer and updated the federated identity credential on the UAMI from Phase 1.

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
Listing 16. Looking up the rebuilt cluster’s issuer and redeploying the UAMI federation configuration

Before rerunning the deployment, update `oidcIssuer` in `main.bicepparam` to the new issuer returned by EKS, and select the intended Azure subscription as described in Phase 1. Retrieving `$issuer` alone does not update the parameter file.

![alt text](6.png)
_Figure 6. Updated OIDC issuer in the UAMI’s federated identity credential_

Figure 6 shows the new EKS cluster’s OIDC issuer on the UAMI’s federated identity credential. With that part of the cross-cloud trust configured, I could move on to testing ESO.

#### Recreate the Namespace and ServiceAccount

I also had to recreate the namespace and service account. This time, the service account had two annotations so ESO could identify the Azure UAMI to use for the token exchange. See `kubernetes/namespace-service-account-ESO.yaml`.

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
    azure.workload.identity/client-id: "<UAMI Client ID>"  # Added in this phase
    azure.workload.identity/tenant-id: "<Azure Tenant ID>" # Added in this phase
automountServiceAccountToken: false
```
Listing 17. Adding two annotations to the ServiceAccount

```powershell
PS D:\POC\kubernetes> kubectl apply -f .\namespace-service-account-ESO.yaml
namespace/acr-wif-lab created
serviceaccount/sa-acr-pull created
```
Listing 18. Recreating the namespace and service account

### Install External Secrets Operator

With the lab infrastructure back in place, I installed ESO. I used `helm upgrade --install` so the same script could handle the initial installation, subsequent runs, and version upgrades.

```yaml
installCRDs: true
replicaCount: 1
leaderElect: false
```
Listing 19. Helm installation values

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
Listing 20. Installing ESO (see `/eso/install.ps1`)

Listing 20 shows the completed installation.

### Create the ACR Token Generator

This resource wraps up the token exchange I spent much of Phase 1 testing. With ESO, a single `ACRAccessToken` resource handles the sequence I previously ran by hand and removes the need to implement it in a CronJob.

I deliberately omitted `spec.scope` so the generator would return an ACR refresh token rather than a repository-scoped access token. The refresh token can be exchanged for an access token within the permissions granted to the underlying identity. See the [ESO ACR generator documentation](https://external-secrets.io/latest/api/generator/acr/).

> See /POC/kubernetes/acr-token-generator.yaml for the manifest.
> The generator obtains credentials dynamically, so this setup works without a `SecretStore` or `ClusterSecretStore`. The Helm installation notes mention those resources.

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
Listing 21. `ACRAccessToken` resource named `acr-token-generator`

```powershell
PS D:\kubernetes> kubectl apply -f .\acr-token-generator.yaml
acraccesstoken.generators.external-secrets.io/acr-token-generator created
```
Listing 22. Creating `acr-token-generator`

### Create the ExternalSecret for Image Pulls

In Phase 1, I ran commands to write the `ACR` refresh token into a Secret. With an `ExternalSecret` in place, ESO obtains a fresh token from ACR at the configured interval and writes it to the Secret.

> See /POC/kubernetes/external-secret.yaml for the manifest.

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
Listing 23. `ExternalSecret` resource named `acr-pull-secret`

```powershell
PS D:\POC\kubernetes> kubectl apply -f .\external-secret.yaml
externalsecret.external-secrets.io/acr-pull-secret created
PS D:\POC\kubernetes> kubectl get externalsecret -n acr-wif-lab
NAME              STORETYPE   STORE   REFRESH INTERVAL   STATUS         READY   LAST SYNC
acr-pull-secret                       5m                 SecretSynced   True    2m52s
```
Listing 24. Creating `acr-pull-secret`

In Listing 23, I set the refresh interval to five minutes so I could observe the result quickly during the PoC. I haven’t determined the best interval for production. The ACR refresh token I examined had a lifetime of 195 minutes according to its `iat` and `exp` claims. This observation does not establish that image pulls succeed throughout the entire lifetime or under subsequent authorization changes.

When choosing a refresh interval, account for the token lifetime, the time available to recover from a failed refresh, the availability of external services, and the possibility of API throttling (HTTP 429) at high token exchange volumes. Issuing a replacement token does not, by itself, demonstrate that the previous token has been invalidated. This PoC did not test revocation, the continued usability of earlier tokens, or recovery from a prolonged refresh failure. Credential lifetime and refresh cadence should therefore be treated as separate design considerations.

### Verify That ESO Obtains an ACR Refresh Token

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
Listing 25. Reading `acrRefreshToken` from the Secret

After creating the `ExternalSecret` and `ACRAccessToken` resources, I used the commands in Listing 25 to confirm that ESO had obtained a refresh token and stored it in the Secret.

```jsonc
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
Listing 26. Payload excerpts of two successive refresh tokens (shown separately for comparison)

In Listing 26, the two refresh tokens have different `jti` (JWT ID), `iat` (issued at), and `exp` (expiration time) values. They were issued about five minutes apart, consistent with the `refreshInterval: 5m` setting on the `ExternalSecret`. Both tokens had a lifetime of 195 minutes.

This confirmed that ESO could use workload identity federation to authenticate across clouds, perform the token exchange, and obtain a new ACR refresh token on the configured schedule. It also updated the Kubernetes Secret. ESO had taken over the sequence I ran manually in Phase 1.

One check remained. Could the container runtime use the Secret generated and maintained by ESO to pull the image?

### Deploy the Workload and Verify the Image Pull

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
Listing 27. Successful Deployment rollout and image pull

The Kubernetes events in Listing 27 show that the `ExternalSecret` reconciliation created and updated the Secret (`secret created` and `secret updated`). After I created the Deployment, Kubernetes recorded the `Pulling`, `Pulled`, `Created`, and `Started` events, and the Pod entered the `Running` phase.

I reused the Phase 1 `deployment.yaml` as-is. The application still referenced the same image pull Secret. ESO now obtained and maintained the credentials behind it, taking over the manual work.

Phase 2 succeeded. In the PoC, EKS’s OIDC capabilities, Microsoft Entra workload identity federation, and ESO’s `ACRAccessToken` generator gave us a cross-cloud image pull flow with continuously refreshed, short-lived credentials and no reliance on long-lived static passwords.

## Related Work

The individual mechanisms explored in this article are established capabilities. Amazon EKS exposes [OIDC discovery endpoints for Kubernetes service account tokens](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html), Microsoft Entra ID supports [workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation), and External Secrets Operator provides an [ACR token generator](https://external-secrets.io/latest/api/generator/acr/).

Microsoft's [msi-acrpull](https://github.com/Azure/msi-acrpull) project also addresses identity-based ACR image authentication at a finer granularity than shared node identities. It uses a dedicated Kubernetes controller to manage registry pull credentials, while this investigation uses a general-purpose secrets operator.

The focus of this investigation is to bring these mechanisms together in a cross-cloud scenario, explain the end-to-end token exchange between Amazon EKS and Azure Container Registry, and validate automated credential refresh using External Secrets Operator.

Rather than introducing a new authentication mechanism, this article explores how existing capabilities can be composed into a reusable platform engineering solution.

## Conclusion

This investigation began with a trade-off we faced while planning a cross-cloud container platform. I had to weigh the overhead of running another container registry against the complexity of managing credentials across clouds. Workload identity federation and External Secrets Operator gave us another option.

In Phase 1, I verified that Amazon EKS and Microsoft Entra ID could establish identity trust and walked through each exchange from the Kubernetes service account JWT to the ACR access token. In Phase 2, I automated the exchanges with ESO and verified that it could refresh the short-lived credential and that the runtime could pull the image.

**Passwordless authentication still uses credentials. It removes the need to create, distribute, and maintain long-lived static passwords in advance.** The value of this approach is that a trust relationship between identities lets the system obtain short-lived credentials when it needs them.

From a platform engineering perspective, what matters to me is whether we can package this cross-cloud authentication flow as a shared platform capability. Developers could get a consistent image delivery experience across AKS and EKS while the platform handles the four-token exchange, credential expiration, and rotation.

Moving from a PoC to production still leaves open questions about permission boundaries, recovery from failed refreshes, long-running reliability, and lifecycle management for ESO itself.

For me, the value of this kind of investigation goes beyond proving that something works. Understanding how it works gives the team more options when making architecture decisions.

**I see that as a worthwhile goal for platform engineering. The platform handles the complexity so developers get a straightforward, secure experience.**

---

*This article was originally written in Traditional Chinese. The English version was translated with AI assistance and reviewed by the author for technical accuracy.*

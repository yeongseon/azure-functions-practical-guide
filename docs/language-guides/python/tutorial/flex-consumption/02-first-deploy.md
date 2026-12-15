---
validation:
  az_cli:
    last_tested: 2026-04-11
    cli_version: 2.83.0
    core_tools_version: 4.8.0
    result: pass
  bicep:
    last_tested:
    result: not_tested
content_sources:

  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies
  diagrams:
    - id: what-you-ll-build
      type: flowchart
      source: self-generated
      justification: Illustrative Python Flex Consumption (FC1) public deployment with tutorial-selected deployment storage identity and off-path telemetry; not a measured trace.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages
        - https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations
        - https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python
        - https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python
        - https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
    - id: what-you-ll-build-2
      type: flowchart
      source: self-generated
      justification: Ordered first-deployment tasks for Flex Consumption; the RBAC propagation wait is a task, not proof of authorization, and endpoint checks do not prove every trigger ran.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to
        - https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python
        - https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python
        - https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
---
# 02 - First Deploy (Flex Consumption)

Deploy the app to Azure Functions Flex Consumption (FC1) using long-form CLI commands only.

**Runtime/build review (2026-10-25, official sources and static checks only):** This track retains Python **3.11**, not the newest supported runtime. See [supported versions](../../python-runtime.md#supported-python-versions) for Python 3.13/3.14 GA on Linux Flex and the regional-availability check. Follow [build-mode guidance](../../python-runtime.md#build-mode-and-version-availability): Flex requests remote build through the deployment, not `SCM_DO_BUILD_DURING_DEPLOYMENT` / `ENABLE_ORYX_BUILD` app settings. Current deployment docs do not state the historical Python 3.14 Flex remote-build exclusion. Historical `validation` metadata is unchanged and does not certify execution on those newer versions.

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.11 | Match the tutorial's deployed example pin |
| Azure Functions Core Tools | v4 | Local host and publishing |
| Azure CLI | 2.61+ | Azure resource provisioning and management |
| Azure subscription | Active | Target for deployment |

!!! info "Flex Consumption plan basics"
    Flex Consumption (FC1) supports VNet integration, identity-based storage, per-function scaling, and remote build workflows.

## What You'll Build

You will provision a Linux Function App on the Flex Consumption plan, publish your Python v2 app, and validate trigger discovery.

!!! tip "Network Scenario Choices"
    This tutorial deploys with **public networking**. FC1 supports VNet integration and private endpoints:

    | Scenario | Description | Guide |
    |----------|-------------|-------|
    | **Public Only** | No VNet (this tutorial) | Current page |
    | **Private Egress** | VNet + Storage PE | [Private Egress](../../../../platform/networking-scenarios/private-egress.md) |
    | **Private Ingress** | + Site Private Endpoint | [Private Ingress](../../../../platform/networking-scenarios/private-ingress.md) |
    | **Fixed Outbound IP** | + NAT Gateway | [Fixed Outbound](../../../../platform/networking-scenarios/fixed-outbound-nat.md) |

    Looking for a **private egress deployment** (VNet + Storage PE)? See [02 - First Deploy (Private Egress)](02a-first-deploy-private-egress.md).

!!! info "Infrastructure Context"
    **Plan**: Flex Consumption (FC1) | **Network**: VNet integration supported | **Storage auth**: SystemAssigned MI

    This Linux FC1 tutorial selects system-assigned managed identity for Blob deployment storage; Flex also supports connection-string deployment authentication. Flex has no Azure Files content-share dependency. Host storage authentication is separate from deployment storage; Linux Consumption can also store packages in Blob storage.

    <!-- diagram-id: what-you-ll-build -->
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 10, "rankSpacing": 60, "padding": 8, "subGraphTitleMargin": {"top": 8, "bottom": 24}}}}%%
flowchart TD
    accTitle: Python 3.11 Linux FC1 public deployment storage
    accDescr: Public HTTPS reaches this Flex app. Deployment storage uses the tutorial-selected system-assigned identity; Application Insights is off-path telemetry. The Storage Services group contains the account and app-package Blob container, not a VNet.
    client(["Internet"])
    app_runtime["Function App<br/>Flex Consumption FC1<br/>Linux Python 3.11"]
    telemetry>"Application<br/>Insights"]
    subgraph STORAGE["<div style='width:180px;text-align:left'>Storage<br/>Services</div>"]
        storage_db[("Storage Account<br/>Blob deployment")]
        DEPLOY[("Blob Container<br/>app-package")]
        storage_db -.->|"[Configured]<br/>Contains"| DEPLOY
    end
    client -->|"[Configured] HTTPS"| app_runtime
    app_runtime -->|"[Configured]<br/>SystemAssigned MI"| storage_db
    app_runtime -.->|"[Configured]<br/>Telemetry"| telemetry
    %% Layout-only tier; adds no requests or deployment steps.
    DEPLOY ~~~ telemetry
    classDef baseNeutral fill:#f2f4f8,stroke:#707e93,stroke-width:1.5px,color:#14202e;
    class client,app_runtime,storage_db,DEPLOY,telemetry baseNeutral;
```

**Reading key:** Solid arrows show HTTPS and authenticated deployment-storage access; dotted arrows show membership and telemetry. The MI label is authentication, not an identity-service transit hop or a universal Flex requirement. Core Tools requests remote build for Python and the processed package resides in `app-package`; this does not prove host-storage permissions or trigger execution ([deployment settings](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to#configure-deployment-settings), [deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies)).

<!-- diagram-id: what-you-ll-build-2 -->
```mermaid
flowchart TD
    accTitle: Python Flex Consumption first-deployment tasks
    accDescr: Tutorial order from variables and login through resource group, storage, container, app, role assignment and propagation wait, settings, publishing and endpoint checks. Waiting is a task, not proof that RBAC propagated; endpoint checks do not prove every trigger executed.
    A[Set variables + login] --> B[Create RG + storage]
    B --> C[Create deployment container]
    C --> D[Create function app]
    D --> E[Assign Storage Blob Data Contributor]
    E --> F[Wait for role propagation]
    F --> G[Set placeholder settings]
    G --> H["func azure functionapp publish"]
    H --> I[Validate endpoints]
```

## Steps

### Step 1 - Set variables and sign in

```bash
export RG="rg-func-python-flex-demo"
export APP_NAME="func-pyflex-$(date +%m%d%H%M)"
export STORAGE_NAME="stpyflex$(date +%m%d)"
export LOCATION="koreacentral"

az login
az account set --subscription "<subscription-id>"
```

| Command/Parameter | Purpose |
|-------------------|---------|
| `export RG="rg-func-python-flex-demo"` | Sets the resource group name for the deployment. |
| `export APP_NAME="..."` | Defines a globally unique name for the Function App using a timestamp. |
| `export STORAGE_NAME="..."` | Sets a unique name for the storage account. |
| `export LOCATION="koreacentral"` | Chooses the Azure region for the deployment. |
| `az login` | Authenticates your CLI session with Azure. |
| `az account set --subscription` | Targets the specific Azure subscription for resource creation. |

### Step 2 - Create resource group and storage account

```bash
az group create --name "$RG" --location "$LOCATION"

az storage account create \
  --name "$STORAGE_NAME" \
  --resource-group "$RG" \
  --location "$LOCATION" \
  --sku Standard_LRS \
  --kind StorageV2
```

| Command/Parameter | Purpose |
|-------------------|---------|
| `az group create` | Provisions a new Azure resource group container. |
| `--name "$RG"` | Specifies the resource group name. |
| `--location "$LOCATION"` | Sets the geographical region for the group. |
| `az storage account create` | Provisions a new Azure Storage account. |
| `--sku Standard_LRS` | Selects locally-redundant storage for cost-efficiency. |
| `--kind StorageV2` | Uses the general-purpose v2 storage account type. |

### Step 3 - Create the deployment container

```bash
az storage container create \
  --name app-package \
  --account-name "$STORAGE_NAME" \
  --auth-mode login
```

| Command/Parameter | Purpose |
|-------------------|---------|
| `az storage container create` | Creates a new blob container within the storage account. |
| `--name app-package` | Names the container that will store deployment zip files. |
| `--auth-mode login` | Uses your Entra ID credentials instead of a connection string. |

!!! warning "Container must exist before function app creation"
    Flex Consumption requires a pre-existing blob container for deployment packages. If the container does not exist, `az functionapp create` fails with a `ContainerNotFound` error.

### Step 4 - Create function app

```bash
az functionapp create \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --storage-account "$STORAGE_NAME" \
  --runtime python \
  --runtime-version 3.11 \
  --functions-version 4 \
  --flexconsumption-location "$LOCATION" \
  --deployment-storage-name "$STORAGE_NAME" \
  --deployment-storage-container-name app-package \
  --deployment-storage-auth-type SystemAssignedIdentity
```

| Command/Parameter | Purpose |
|-------------------|---------|
| `az functionapp create` | Provisions the core Function App resource. |
| `--runtime python` | Selects the Python execution environment. |
| `--runtime-version 3.11` | Pins the Python version to 3.11. |
| `--functions-version 4` | Uses version 4 of the Azure Functions runtime host. |
| `--flexconsumption-location` | Specifies the region for the Flex Consumption plan. |
| `--deployment-storage-name` | Links the app to the deployment storage account. |
| `--deployment-storage-container-name` | Targets the specific container for package storage. |
| `--deployment-storage-auth-type` | Uses Managed Identity for secure access to deployment blobs. |

!!! note "Flex Consumption vs Consumption CLI differences"
    Flex Consumption uses `--flexconsumption-location` instead of `--consumption-plan-location`. It also requires `--deployment-storage-name`, `--deployment-storage-container-name`, and `--deployment-storage-auth-type` parameters.

### Step 5 - Assign Storage Blob Data Contributor role

The managed identity needs explicit permission to upload deployment packages to blob storage:

```bash
PRINCIPAL_ID=$(az functionapp identity show \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --query principalId \
  --output tsv)

STORAGE_ID=$(az storage account show \
  --name "$STORAGE_NAME" \
  --resource-group "$RG" \
  --query id \
  --output tsv)

az role assignment create \
  --assignee "$PRINCIPAL_ID" \
  --role "Storage Blob Data Contributor" \
  --scope "$STORAGE_ID"

# Wait for role assignment propagation (30-60 seconds)
echo "Waiting for role assignment propagation..."
sleep 60
```

| Command/Parameter | Purpose |
|-------------------|---------|
| `az functionapp identity show` | Retrieves the principal ID of the function app's managed identity. |
| `az storage account show` | Retrieves the Azure resource ID of the deployment storage account. |
| `az role assignment create` | Grants the function app permission to upload deployment packages to blob storage. |
| `sleep 60` | Waits for Azure RBAC propagation before attempting the first publish. |

!!! warning "Wait before publishing"
    If you run `func azure functionapp publish` immediately after the role assignment, the deployment can fail with a blob storage `403` error while RBAC changes are still propagating. Wait 30-60 seconds first.

### Step 6 - Set placeholder trigger settings

```bash
STORAGE_CONN=$(az storage account show-connection-string \
  --name "$STORAGE_NAME" \
  --resource-group "$RG" \
  --output tsv)

az functionapp config appsettings set \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --settings \
    "QueueStorage=$STORAGE_CONN" \
    "TIMER_LAB_SCHEDULE=0 */5 * * * *"
```

| Command/Parameter | Purpose |
|-------------------|---------|
| `az storage account show-connection-string` | Retrieves the full connection string for the storage account. |
| `az functionapp config appsettings set` | Updates the application settings for the Function App. |
| `--settings` | Defines the key-value pairs required by the function triggers. |

!!! warning "Placeholder settings prevent host errors"
    The Python v2 reference app includes triggers for Queue and Timer. If these connection settings are missing, the Functions host enters an `Error` state and cannot index any functions.

### Step 7 - Publish app

```bash
cd apps/python && func azure functionapp publish "$APP_NAME"
```

| Command/Parameter | Purpose |
|-------------------|---------|
| `cd apps/python` | Moves the terminal into the source code directory. |
| `func azure functionapp publish` | Bundles, uploads, and triggers a remote build for the app. |

!!! note "Upload size"
    Python function apps are typically smaller than Node.js (~6.5 MB vs ~49 MB) as dependencies are installed remotely.

### Step 8 - Validate deployment

```bash
# List deployed functions
az functionapp function list \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --output table

# Test the health endpoint
curl --request GET "https://$APP_NAME.azurewebsites.net/api/health"

# Test the hello endpoint
curl --request GET "https://$APP_NAME.azurewebsites.net/api/hello/FlexTest"
```

| Command/Parameter | Purpose |
|-------------------|---------|
| `az functionapp function list` | Queries ARM to retrieve the list of indexed functions. |
| `--output table` | Formats the function list as a readable text table. |
| `curl --request GET` | Sends an HTTP GET request to verify the live endpoints. |


### Step 9 - Review Flex Consumption-specific notes

- Flex Consumption routes all traffic through the integrated VNet by default once configured.
- Flex Consumption does not support a complete custom Function App container image. This package deployment uses the GA code-package model. Flex Consumption also offers a separate worker-only Linux `amd64` container image for OS-level dependencies in preview for Python 3.13-3.15; see [deployment model comparison](../../../../platform/hosting.md#deployment-model-code-package-ga-vs-worker-only-container-preview) and [Use OS-level dependencies via containers with Azure Functions Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies).
- Use long-form CLI flags for maintainable runbooks.

## Verification

Function list output (showing key fields):

```json
[
  {
    "name": "helloHttp",
    "type": "Microsoft.Web/sites/functions",
    "invokeUrlTemplate": "https://<app-name>.azurewebsites.net/api/hello/{name?}",
    "language": "python",
    "isDisabled": false
  }
]
```

Health endpoint response:

```json
{"status":"healthy","timestamp":"2026-04-11T10:00:00.000Z","version":"1.0.0"}
```

Hello endpoint response:

```json
{"message":"Hello, FlexTest"}
```

## Next Steps

- **Add VNet integration**: See [Private Egress](../../../../platform/networking-scenarios/private-egress.md) for VNet + Storage PE
- **Private egress deployment**: See [02 - First Deploy (Private Egress)](02a-first-deploy-private-egress.md) for VNet + Storage PE tutorial

> **Next:** [03 - Configuration](03-configuration.md)

## See Also

- [Tutorial Overview & Plan Chooser](../index.md)
- [Python Language Guide](../../index.md)
- [Platform: Hosting Plans](../../../../platform/hosting.md)
- [Operations: Deployment](../../../../operations/deployment.md)
- [Recipes Index](../../recipes/index.md)

## Sources

- [Python versions and OS support](https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages)
- [Functions storage](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations)
- [Manage Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to)
- [Functions deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies)
- [Functions monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring)
- [App managed identity](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity)
- [Azure Functions Python developer guide (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python)
- [Create your first Azure Function with Core Tools (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python)
- [Azure Functions Flex Consumption plan (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)
- [Use OS-level dependencies via containers with Azure Functions Flex Consumption (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies)

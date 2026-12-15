---
validation:
  az_cli:
    last_tested: 2026-04-10
    cli_version: 2.83.0
    core_tools_version: 4.8.0
    result: pass
  bicep:
    last_tested:
    result: not_tested
content_sources:

  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-node
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
  diagrams:
    - id: what-you-ll-build
      type: flowchart
      source: self-generated
      justification: Flow view of what you ll build, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node
        - https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-node
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan
---
# 03 - Configuration (Premium)

Manage environment settings, runtime options, and host behavior per environment.

## Prerequisites

- You completed [02 - First Deploy](02-first-deploy.md).
- Your function app is running on the Premium plan and responding to HTTP requests.

| Tool | Version | Purpose |
|---|---|---|
| Node.js | 20+ | Local runtime and package execution |
| Azure Functions Core Tools | v4 | Local host and publishing |
| Azure CLI | 2.61+ | Azure resource provisioning and management |

!!! info "Plan basics"
    Premium provides always-warm instances, VNet integration, deployment slots, and unlimited timeout support.

## What You'll Build

You will apply required app settings for the Node.js worker and runtime extension, then validate effective settings in Azure.
You will also tune host-level timeout behavior appropriate for the Premium plan characteristics.

!!! info "Infrastructure Context"
    **Plan**: Premium (EP1) | **Config model**: `siteConfig.appSettings` (classic)

    Premium stores app settings in `siteConfig.appSettings`; this tutorial configures the host timeout separately in `host.json`.

    <!-- diagram-id: what-you-ll-build -->
```mermaid
flowchart TD
    accTitle: Node.js Premium EP1 configuration categories
    accDescr: Azure CLI updates app settings on the Premium EP1 app. R, N and H classify runtime settings, the Node.js heap example and the separate host.json timeout; the adjacent key gives their full names.
    CLI[az CLI] -->|appsettings set| FA[Function App\nPremium EP1]
    FA --> RUNTIME["R: Runtime config"]
    FA --> NODE["N: Node.js config"]
    FA --> HOST["H: host.json"]
    %% Layout-only links tier categories; they add no configuration steps or semantic arrows.
    RUNTIME ~~~ NODE
    NODE ~~~ HOST

    style FA fill:#ff8c00,color:#fff
```

| Key | Configuration shown |
|---|---|
| R | Runtime Config: app settings `FUNCTIONS_WORKER_RUNTIME=node` and `FUNCTIONS_EXTENSION_VERSION=~4`. The latter selects Functions runtime 4.x, not the Node.js programming-model version. |
| N | Node.js Config: `--max-old-space-size=4096`, passed through `languageWorkers__node__arguments`, is the tutorial's heap-limit example, not a recommendation for EP1's available memory. |
| H | `host.json`: `functionTimeout=-1` permits unbounded execution subject to platform shutdowns and the separate HTTP response limit. It is not set by the depicted `appsettings set` command. |

**Reading key:** App-to-category arrows classify configuration; they are not execution steps or network requests. Size the Node.js heap limit to the selected plan instance.

| CLI element | Explanation |
|---|---|
| Command(s) | `az CLI]` |
| Key flags | `--max-old-space-size` |
| Variables | None |
| Expected result | Azure CLI completes successfully and returns JSON, table, or no output depending on the command; verify the next documented check before continuing. |


## Steps

### Step 1 — Configure app settings

```bash
az functionapp config appsettings set \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --settings \
    "FUNCTIONS_WORKER_RUNTIME=node" \
    "FUNCTIONS_EXTENSION_VERSION=~4" \
    "languageWorkers__node__arguments=--max-old-space-size=4096"
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings set` |
| Key flags | `--name`, `--resource-group`, `--settings`, `--max-old-space-size` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI applies the configuration change; confirm the returned JSON or follow-up query shows the expected value. |


Expected output (abridged):

```json
[
  {
    "name": "FUNCTIONS_WORKER_RUNTIME",
    "value": "node"
  },
  {
    "name": "FUNCTIONS_EXTENSION_VERSION",
    "value": "~4"
  },
  {
    "name": "languageWorkers__node__arguments",
    "value": "--max-old-space-size=4096"
  }
]
```

### Step 2 — Configure host timeout

Premium supports unlimited function timeout. Set `functionTimeout` to `"-1"` in `host.json`:

```json
{
  "version": "2.0",
  "functionTimeout": "-1"
}
```

!!! tip "Timeout comparison by plan"
    | Plan | Default timeout | Maximum |
    |---|---|---|
    | Consumption | 5 min | 10 min |
    | Flex Consumption | 30 min | Unlimited (with `always-ready`) |
    | Premium | 30 min | Unlimited (`-1`) |
    | Dedicated | 30 min | Unlimited (`-1`) |

### Step 3 — Validate effective config

```bash
az functionapp config appsettings list \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --query "[].{name:name, slotSetting:slotSetting}" \
  --output table
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings list` |
| Key flags | `--name`, `--resource-group`, `--query`, `--output` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI returns name and slot-setting pairs only; confirm the expected setting names are present before continuing. |

!!! note "Share names, not values"
    `appsettings list` returns setting values by default, which can include connection strings and keys. The `--query` above projects only `name` and `slotSetting`. To confirm one non-sensitive setting's value, filter on its exact name, e.g. `--query "[?name=='FUNCTIONS_WORKER_RUNTIME'].value" --output tsv`; never do this for names that can hold secrets (connection strings, `*_KEY`, `*_SECRET`, `AzureWebJobsStorage`, `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`).

Expected output (key rows):

```text
Name                               SlotSetting
---------------------------------  -------------
FUNCTIONS_WORKER_RUNTIME           False
FUNCTIONS_EXTENSION_VERSION        False
languageWorkers__node__arguments   False
```

### Step 4 — Verify platform-managed settings

Premium automatically creates these settings during provisioning:

```bash
az functionapp config appsettings list \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --query "[?name=='WEBSITE_CONTENTAZUREFILECONNECTIONSTRING' || name=='WEBSITE_CONTENTSHARE' || name=='AzureWebJobsStorage'].{Name:name, Value:'(set)'}" \
  --output table
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings list` |
| Key flags | `--name`, `--resource-group`, `--query`, `--output` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI applies the configuration change; confirm the returned JSON or follow-up query shows the expected value. |


Expected output:

```text
Name                                      Value
----------------------------------------  -------
AzureWebJobsStorage                       (set)
WEBSITE_CONTENTAZUREFILECONNECTIONSTRING   (set)
WEBSITE_CONTENTSHARE                       (set)
```

!!! warning "Do not delete content share settings"
    `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` and `WEBSITE_CONTENTSHARE` are required by Premium for Azure Files-based deployment. Removing them will cause the function app to fail.

### Plan-specific notes

- Premium plans require Azure Files content share settings (`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` and `WEBSITE_CONTENTSHARE`) for content storage behavior.
- All app settings can be freely set/updated via `az functionapp config appsettings set` (unlike Flex Consumption which blocks `FUNCTIONS_WORKER_RUNTIME`).
- Use an EP plan such as EP1 and configure always-ready capacity for low-latency APIs.
- Use long-form CLI flags for maintainable runbooks.

## Verification

```text
Name                              Value
--------------------------------  -------------------------
FUNCTIONS_WORKER_RUNTIME          node
FUNCTIONS_EXTENSION_VERSION       ~4
languageWorkers__node__arguments  --max-old-space-size=4096
```

The table confirms required Node.js worker settings are applied to the deployed app.

## See Also
- [Tutorial Overview & Plan Chooser](../index.md)
- [Node.js Language Guide](../../index.md)
- [Platform: Hosting Plans](../../../../platform/hosting.md)
- [Operations: Deployment](../../../../operations/deployment.md)
- [Recipes Index](../../recipes/index.md)

## Sources
- [Azure Functions Node.js developer guide (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node)
- [Create your first Azure Function with Core Tools (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-node)
- [Azure Functions hosting options (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
- [App settings reference (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings)
- [host.json reference (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json)
- [Premium hosting and memory considerations (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan)

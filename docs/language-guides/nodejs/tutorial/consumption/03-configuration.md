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
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
  diagrams:
    - id: what-you-ll-build
      type: flowchart
      source: self-generated
      justification: Flow view of what you ll build, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
    - id: what-you-ll-build-2
      type: flowchart
      source: self-generated
      justification: Flow view of what you ll build 2, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
---
# 03 - Configuration (Consumption)

Manage environment settings, runtime options, and host behavior per environment.

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 20+ | Local runtime and package execution |
| Azure Functions Core Tools | v4 | Local host and publishing |
| Azure CLI | 2.61+ | Azure resource provisioning and management |

!!! info "Consumption plan basics"
    Consumption (Y1) is serverless with scale-to-zero, up to 200 instances, 1.5 GB memory per instance, and a default 5-minute timeout (max 10 minutes).

## What You'll Build

You will configure runtime and host settings for a Linux Consumption Function App and verify the effective app configuration.

!!! info "Infrastructure Context"
    **Plan**: Consumption (Y1) | **Network**: Public internet only | **VNet**: ❌ Not supported

    This tutorial modifies app settings on an existing Consumption function app.

    <!-- diagram-id: what-you-ll-build -->
```mermaid
flowchart TD
    accTitle: Node.js Linux Consumption Y1 configuration surfaces
    accDescr: Azure CLI updates app settings and site configuration on the Consumption Y1 app. The configuration list distinguishes worker and Functions runtime settings from the linuxFxVersion site property.
    CLI["Azure CLI"] -->|"appsettings set"| FA[Function App\nConsumption Y1]
    CLI -->|"config set"| FA
    FA -->|reads| SETTINGS["Configuration<br/>App settings:<br/>FUNCTIONS_WORKER_RUNTIME<br/>FUNCTIONS_EXTENSION_VERSION<br/>Site property: linuxFxVersion"]

    style FA fill:#0078d4,color:#fff
```

<!-- diagram-id: what-you-ll-build-2 -->
```mermaid
flowchart TD
    accTitle: Node.js Linux Consumption configuration task order
    accDescr: Set app settings, select linuxFxVersion, configure the host timeout, then validate effective configuration. These are tutorial tasks, not automatic propagation or evidence of an Azure run.
    A[Set app settings] --> B[Set linuxFxVersion]
    B --> C[Configure host timeout]
    C --> D[Validate effective config]
```

## Steps

### Step 1 - Set variables (if not already set)

```bash
export RG="rg-func-node-consumption-demo"
export APP_NAME="<your-function-app-name>"
export LOCATION="koreacentral"
```

### Step 2 - Configure app settings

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


### Step 3 - Set Node.js runtime version

```bash
az functionapp config set \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --linux-fx-version "Node|20"
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config set` |
| Key flags | `--name`, `--resource-group`, `--linux-fx-version` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI applies the configuration change; confirm the returned JSON or follow-up query shows the expected value. |


!!! note "Node version setting on Linux Consumption"
    Linux Consumption uses `linuxFxVersion` for runtime selection. The format is `Node|20` (case-sensitive pipe separator). Verify with `az functionapp config show`.

### Step 4 - Configure host timeout

Update `host.json` with the maximum timeout for Consumption:

```json
{
  "version": "2.0",
  "functionTimeout": "00:10:00"
}
```

!!! warning "Consumption timeout limit"
    Consumption plan has a hard maximum of 10 minutes (`00:10:00`). Setting a higher value will cause a deployment error. Premium and Dedicated plans support longer timeouts.

### Step 5 - Validate effective config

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
| Expected result | Azure CLI returns name and slot-setting pairs only; confirm the three settings below are present before continuing. |

!!! note "Share names, not values"
    `appsettings list` returns setting values by default, which can include connection strings and keys. The `--query` above projects only `name` and `slotSetting`. To confirm one non-sensitive setting's value, filter on its exact name, e.g. `--query "[?name=='FUNCTIONS_WORKER_RUNTIME'].value" --output tsv`; never do this for names that can hold secrets (connection strings, `*_KEY`, `*_SECRET`, `AzureWebJobsStorage`, `APPLICATIONINSIGHTS_CONNECTION_STRING`, `WEBSITE_RUN_FROM_PACKAGE`).

### Step 6 - Review Consumption-specific notes

- Use `--consumption-plan-location` for app creation and expect cold starts under idle periods.
- Use long-form CLI flags for maintainable runbooks.
- Keep `FUNCTIONS_WORKER_RUNTIME=node` across all environments.

## Verification

The projected `appsettings list` command should show at least these three names:

```json
[
  {
    "name": "FUNCTIONS_WORKER_RUNTIME",
    "slotSetting": false
  },
  {
    "name": "FUNCTIONS_EXTENSION_VERSION",
    "slotSetting": false
  },
  {
    "name": "languageWorkers__node__arguments",
    "slotSetting": false
  }
]
```

The values shown in Step 2 (`node`, `~4`, `--max-old-space-size=4096`) are what you configured; none of these three names can hold secrets, so you may confirm one individually with the scoped `--query` pattern from Step 5 if needed.

Verify the `linuxFxVersion` setting:

```bash
az functionapp config show \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --query "linuxFxVersion" \
  --output tsv
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config show` |
| Key flags | `--name`, `--resource-group`, `--query`, `--output` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI applies the configuration change; confirm the returned JSON or follow-up query shows the expected value. |


Expected output:

```text
Node|20
```

## Next Steps

> **Next:** [04 - Logging and Monitoring](04-logging-monitoring.md)

## See Also

- [Tutorial Overview & Plan Chooser](../index.md)
- [Node.js Language Guide](../../index.md)
- [Platform: Hosting Plans](../../../../platform/hosting.md)
- [Operations: Deployment](../../../../operations/deployment.md)
- [Recipes Index](../../recipes/index.md)

## Sources

- [Azure Functions Node.js developer guide (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node)
- [Azure Functions app settings reference (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings)
- [Azure Functions hosting options (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)

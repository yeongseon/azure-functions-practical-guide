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
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
  diagrams:
    - id: what-you-ll-build
      type: flowchart
      source: self-generated
      justification: Flow view of what you ll build, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings
        - https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
    - id: what-you-ll-build-2
      type: flowchart
      source: self-generated
      justification: Flow view of what you ll build 2, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings
        - https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
---
# 03 - Configuration (Flex Consumption)

Manage environment settings, runtime options, and host behavior per environment.

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 20+ | Local runtime and package execution |
| Azure Functions Core Tools | v4 | Local host and publishing |
| Azure CLI | 2.61+ | Azure resource provisioning and management |

!!! info "Flex Consumption plan basics"
    Flex Consumption (FC1) supports VNet integration, identity-based storage, per-function scaling, and remote build workflows.

## What You'll Build

You will configure runtime and host settings for a Flex Consumption Function App and verify the effective app configuration.

!!! info "Infrastructure Context"
    **Plan**: Flex Consumption (FC1) | **Network**: VNet integration supported

    This tutorial modifies app settings on an existing Flex Consumption function app.

    <!-- diagram-id: what-you-ll-build -->
```mermaid
flowchart TD
    accTitle: Node.js Flex Consumption FC1 app-setting configuration
    accDescr: Azure CLI updates app settings on the Flex Consumption FC1 app. Node.js arguments are shown separately from the platform-managed FUNCTIONS_EXTENSION_VERSION setting.
    CLI["Azure CLI"] -->|"appsettings set"| FA[Function App\nFlex Consumption FC1]
    FA -->|reads| SETTINGS["App settings<br/>languageWorkers__node__arguments<br/>FUNCTIONS_EXTENSION_VERSION<br/>(platform-managed on Flex)"]

    style FA fill:#0078d4,color:#fff
```

**Reading key:** On Flex Consumption, `FUNCTIONS_EXTENSION_VERSION` is platform-managed and should not be set manually; language/runtime-stack selection uses `functionAppConfig.runtime`. The setting name is retained here to distinguish it from the Node.js argument setting, not to endorse manually setting it in Step 2. Size any heap-limit example to the selected instance's memory.

<!-- diagram-id: what-you-ll-build-2 -->
```mermaid
flowchart TD
    accTitle: Node.js Flex Consumption configuration task order
    accDescr: Set app settings, configure the host timeout, then validate effective configuration. This Flex Consumption task order does not imply runtime-stack selection through app settings or a successful Azure run.
    A[Set app settings] --> B[Configure host timeout]
    B --> C[Validate effective config]
```

## Steps

### Step 1 - Set variables (if not already set)

```bash
export RG="rg-func-node-flex-demo"
export APP_NAME="<your-function-app-name>"
```

### Step 2 - Configure app settings

```bash
az functionapp config appsettings set \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --settings \
    "FUNCTIONS_EXTENSION_VERSION=~4" \
    "languageWorkers__node__arguments=--max-old-space-size=4096"
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings set` |
| Key flags | `--name`, `--resource-group`, `--settings`, `--max-old-space-size` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI applies the configuration change; confirm the returned JSON or follow-up query shows the expected value. |


!!! warning "`FUNCTIONS_WORKER_RUNTIME` is platform-managed on Flex Consumption"
    Unlike Consumption and Premium plans, Flex Consumption does **not** allow setting `FUNCTIONS_WORKER_RUNTIME` via app settings. Attempting to set it returns an error:

    ```text
    ERROR: The following app setting (Site.SiteConfig.AppSettings.FUNCTIONS_WORKER_RUNTIME)
    for Flex Consumption sites is invalid. Please remove or rename it before retrying.
    ```

    The runtime is configured automatically by the `--runtime node` parameter during `az functionapp create`.

### Step 3 - Configure host timeout

Update `host.json` with the timeout. Flex Consumption supports unlimited timeout (`-1`):

```json
{
  "version": "2.0",
  "functionTimeout": "-1"
}
```

!!! note "Flex Consumption timeout"
    Flex Consumption supports `"functionTimeout": "-1"` for unlimited execution time on HTTP triggers. This is a significant advantage over Consumption (max 10 minutes). Timer and queue triggers may still have platform-imposed limits.

### Step 4 - Validate effective config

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
    `appsettings list` returns setting values by default, which can include connection strings and keys. The `--query` above projects only `name` and `slotSetting`. To confirm one non-sensitive setting's value, filter on its exact name, e.g. `--query "[?name=='FUNCTIONS_EXTENSION_VERSION'].value" --output tsv`; never do this for names that can hold secrets (connection strings, `*_KEY`, `*_SECRET`, `AzureWebJobsStorage`, `APPLICATIONINSIGHTS_CONNECTION_STRING`).

### Step 5 - Review Flex Consumption-specific notes

- Flex Consumption routes all traffic through the integrated VNet by default once configured.
- `FUNCTIONS_WORKER_RUNTIME` is platform-managed — do not set it manually.
- Use long-form CLI flags for maintainable runbooks.

## Verification

The projected `appsettings list` command should show at least these names:

```text
Name                                    SlotSetting
---------------------------------------  -------------
FUNCTIONS_EXTENSION_VERSION              False
languageWorkers__node__arguments         False
AzureWebJobsStorage                      False
APPLICATIONINSIGHTS_CONNECTION_STRING    False
```

!!! note "No `FUNCTIONS_WORKER_RUNTIME` in the list"
    On Flex Consumption, `FUNCTIONS_WORKER_RUNTIME` does not appear in app settings because it is managed at the platform level via `functionAppConfig.runtime.name`.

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
- [Azure Functions Flex Consumption plan (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)

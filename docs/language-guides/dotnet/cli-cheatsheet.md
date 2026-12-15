---
content_sources:

  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json
  diagrams:
    - id: cli-cheatsheet
      type: flowchart
      source: self-generated
      justification: Flow view of cli cheatsheet, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json
---
# CLI Cheatsheet

Quick command reference for .NET isolated worker development, deployment, and operations.

<!-- diagram-id: cli-cheatsheet -->
```mermaid
flowchart TD
    accTitle: CLI cheatsheet reading flow
    accDescr: The illustrated workflow proceeds from Configuration to Build, Deploy and Observe.
    A[Configuration] --> B[Build]
    B --> C[Deploy]
    C --> D[Observe]
```

## Topic/Command Groups

### Project setup and local run
```bash
func init MyProject --worker-runtime dotnet-isolated
cd MyProject
func new --template "HTTP trigger" --name HttpFunction
dotnet build
func start
```

### Deployment
```bash
dotnet publish --configuration Release --output ./publish
func azure functionapp publish "$APP_NAME"
az functionapp create   --name "$APP_NAME"   --resource-group "$RG"   --storage-account "$STORAGE_NAME"   --runtime dotnet-isolated   --runtime-version 8   --functions-version 4   --os-type Linux
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp create` |
| Key flags | `--configuration`, `--output`, `--name`, `--resource-group`, `--storage-account`, `--runtime`, `--runtime-version`, `--functions-version`, `--os-type` |
| Variables | `$APP_NAME`, `$RG`, `$STORAGE_NAME` |
| Expected result | Azure CLI returns provisioning details; confirm the resource name and successful provisioning state before continuing. |


### Operations
```bash
az functionapp config appsettings list --name "$APP_NAME" --resource-group "$RG" --query "[].{name:name, slotSetting:slotSetting}" --output table
az functionapp log tail --name "$APP_NAME" --resource-group "$RG"
az functionapp restart --name "$APP_NAME" --resource-group "$RG"
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings list`, `az functionapp log tail`, `az functionapp restart` |
| Key flags | `--name`, `--resource-group`, `--query`, `--output` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI applies the configuration change; confirm the returned JSON or follow-up query shows the expected value. The `appsettings list` call projects only setting names and slot-setting flags, never values, for safe shareable diagnostics. |

!!! note "Inspecting an actual setting value"
    `az functionapp config appsettings list` without `--query` returns setting values, which can include connection strings and keys. For a single known-safe value use `--query "[?name=='FUNCTIONS_WORKER_RUNTIME'].value" --output tsv`; for secrets, fetch locally instead (see [03 - Configuration](tutorial/consumption/03-configuration.md#step-5-verify-effective-settings)).


## See Also
- [.NET Language Guide](index.md)
- [.NET Runtime](dotnet-runtime.md)
- [.NET Isolated Worker Model](isolated-worker-model.md)
- [Recipes Index](recipes/index.md)

## Sources
- [Azure Functions .NET isolated worker guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide)
- [Azure Functions host.json reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json)

---
content_sources:

  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/cli/azure/functionapp
  diagrams:
    - id: topic-command-groups
      type: flowchart
      source: self-generated
      justification: Flow view of topic command groups, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java
        - https://learn.microsoft.com/en-us/cli/azure/functionapp
---
# CLI Cheatsheet

Quick reference for Java Azure Functions operational workflows.

## Topic/Command Groups

<!-- diagram-id: topic-command-groups -->
```mermaid
flowchart TD
    accTitle: Java guide command groups
    accDescr: In this Maven-based guide, func commands support local development, az functionapp covers cloud operations, and mvn covers build and deployment; these are three tool categories, not a required execution order.
    A["func<br/>commands"] --> B["Local<br/>development"]
    C["az<br/>functionapp"] --> D["Cloud<br/>operations"]
    E[mvn] --> F["Build<br/>and deploy"]
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp]` |
| Key flags | None |
| Variables | None |
| Expected result | Azure CLI completes successfully and returns JSON, table, or no output depending on the command; verify the next documented check before continuing. |


### Core Tools

```bash
# Java project scaffolding uses Maven archetype, not func init --java
mvn archetype:generate -DarchetypeGroupId=com.microsoft.azure -DarchetypeArtifactId=azure-functions-archetype
func start
```

### Maven

```bash
mvn clean package
mvn azure-functions:deploy -DfunctionAppName=$APP_NAME
```

### Azure CLI

```bash
az functionapp create --name $APP_NAME --resource-group $RG --storage-account $STORAGE_NAME --plan $PLAN_NAME --runtime java --runtime-version 17 --functions-version 4 --os-type linux
az functionapp config appsettings list --name $APP_NAME --resource-group $RG --query "[].{name:name, slotSetting:slotSetting}" --output table
az functionapp log tail --name $APP_NAME --resource-group $RG
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp create`, `az functionapp config appsettings list`, `az functionapp log tail` |
| Key flags | `--name`, `--resource-group`, `--storage-account`, `--plan`, `--runtime`, `--runtime-version`, `--functions-version`, `--os-type`, `--query`, `--output` |
| Variables | `$APP_NAME`, `$RG`, `$STORAGE_NAME`, `$PLAN_NAME` |
| Expected result | Azure CLI returns provisioning details; confirm the resource name and successful provisioning state before continuing. The `appsettings list` call projects only setting names and slot-setting flags, never values, for safe shareable diagnostics. |

!!! note "Inspecting an actual setting value"
    `az functionapp config appsettings list` without `--query` returns setting values, which can include connection strings and keys. For a single known-safe value use `--query "[?name=='FUNCTIONS_WORKER_RUNTIME'].value" --output tsv`; for secrets, fetch locally instead (see [03 - Configuration](tutorial/consumption/03-configuration.md#step-5-verify-effective-settings)).


## See Also

- [Java Runtime](java-runtime.md)
- [Annotation Programming Model](annotation-programming-model.md)
- [Operations Overview](../../operations/index.md)

## Sources

- [Azure Functions Java developer guide (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java)
- [Azure Functions CLI reference (Microsoft Learn)](https://learn.microsoft.com/en-us/cli/azure/functionapp)

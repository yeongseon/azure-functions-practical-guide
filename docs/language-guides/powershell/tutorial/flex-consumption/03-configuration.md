---
validation:
  az_cli:
    last_tested:
    cli_version:
    core_tools_version:
    result: not_tested
  bicep:
    last_tested:
    result: not_tested
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local
---
# 03 - Configuration (Flex Consumption)

Manage app settings, connection strings, and PowerShell module dependencies for your Flex Consumption (FC1) app.

## App Settings

```bash
az functionapp config appsettings set \
  --name $APP_NAME \
  --resource-group $RG \
  --settings "GreetingPrefix=Hello" "FUNCTIONS_WORKER_RUNTIME_VERSION=7.4"
```
| Command/Parameter | Purpose |
| --- | --- |
| `az functionapp config appsettings set` | Add or update application settings on the function app. |
| `--name` | Name of the function app. |
| `--resource-group` | Resource group that contains the function app. |
| `--settings` | Key=value application settings to apply. |

Read settings in PowerShell with `$env:GreetingPrefix`.

## Module Dependencies

Managed dependencies are **not** supported on Flex Consumption. Bundle modules into a `Modules` folder before publishing:

```bash
pwsh -c "Save-Module -Name Az.Accounts -Path ./Modules"
```

The `Modules` folder is added to `$env:PSModulePath` for autoloading.

## Verification

```bash
# GreetingPrefix is a non-sensitive setting, so an explicit scoped filter is safe here;
# never query raw values for names that can hold secrets (connection strings, *_KEY, *_SECRET,
# *_TOKEN, AzureWebJobsStorage, WEBSITE_RUN_FROM_PACKAGE, APPLICATIONINSIGHTS_CONNECTION_STRING)
az functionapp config appsettings list \
  --name $APP_NAME \
  --resource-group $RG \
  --query "[?name=='GreetingPrefix'].value" \
  --output tsv
```

| Command/Parameter | Purpose |
| --- | --- |
| `az functionapp config appsettings list` | List the application settings on the function app. |
| `--name` | Name of the function app. |
| `--resource-group` | Resource group that contains the function app. |
| `--query` | JMESPath filter scoped to the single known non-sensitive setting (`GreetingPrefix`); returns its value only, not the full settings list. |
| `--output` | Output format (`tsv`). |

Confirm the output is `Hello`, the expected value of `GreetingPrefix`.

## Next Steps

With configuration in place, wire up observability.

> **Next:** [04 - Logging & Monitoring](04-logging-monitoring.md)


## See Also

- [Tutorial Overview & Plan Chooser](../index.md)
- [PowerShell Language Guide](../../index.md)
- [Platform: Hosting Plans](../../../../platform/hosting.md)
- [Operations: Deployment](../../../../operations/deployment.md)
- [Recipes Index](../../recipes/index.md)

## Sources

- [PowerShell developer reference (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell)
- [Flex Consumption plan (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)
- [Run Functions locally with Core Tools (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local)

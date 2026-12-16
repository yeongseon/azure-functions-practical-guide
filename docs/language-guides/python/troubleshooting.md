---
content_sources:

  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local
  diagrams:
    - id: troubleshooting
      type: flowchart
      source: self-generated
      justification: Flow view of troubleshooting, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local
        - https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions
        - https://learn.microsoft.com/en-us/azure/azure-functions/streaming-logs
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies
        - https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options
---
# Troubleshooting

This reference covers the most common issues encountered when developing and deploying Azure Functions Python v2 apps, organised as **Problem → Cause → Solution**.

<!-- diagram-id: troubleshooting -->
```mermaid
flowchart TD
    accTitle: Python v2 troubleshooting decision flow
    accDescr: Illustrative triage. Startup or import failure leads to startup and import logs; otherwise check route or configuration, then dependencies or runtime. Yes branches select host.json and blueprint registration, or requirements and remote build; the final No branch checks identity, networking and DNS. These are investigation paths, not confirmed causes.
    A([Issue observed]) --> B{"Startup/import<br/>failure?"}
    B -->|Yes| C["Inspect startup<br/>and import logs"]
    B -->|No| D{"Route/config<br/>issue?"}
    D -->|Yes| E["Validate host.json<br/>and blueprint<br/>registration"]
    D -->|No| F{"Dependency/runtime<br/>issue?"}
    F -->|Yes| G["Validate requirements<br/>and remote build"]
    F -->|No| H["Check identity,<br/>networking, and DNS"]
    %% Layout-only links serialize outcomes; they add no diagnostic steps or arrows.
    C ~~~ D
    E ~~~ F
    G ~~~ H
```

**Reading key:** Follow Yes/No branches to the next investigation, not a proven root cause.
For Python v2, inspect `function_app.py` imports and registered blueprints when functions are not discovered; the model requires Functions runtime 4.x.
Python function apps run on Linux in Azure. For logs, use [Application Insights Live Metrics](https://learn.microsoft.com/en-us/azure/azure-functions/streaming-logs) when connected; built-in log streaming is unavailable on Linux Consumption and shows only one instance on supported plans.
For dependencies, check `requirements.txt` and Linux/Python-version compatibility. [Remote build](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies#remote-build) uses deployment parameters on Flex Consumption, versus Oryx/build app settings on Linux Consumption, Premium and Dedicated; a compatible [prebuilt dependency package](https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options#local-build) is an alternative, not a missing remote-build fault.


## 1. Functions Not Found After Deploy

**Problem:** After deploying to Azure, navigating to the function app shows no functions. The Functions list in the Azure Portal is empty, and hitting endpoints returns 404.

**Cause:** On current runtimes (4.x+), worker indexing is enabled by default. An empty function list is more commonly caused by startup/import failures during app load.

**Solution:**

```bash
# Check startup errors first
az functionapp log tail \
  --name $APP_NAME \
  --resource-group $RG
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp log tail` |
| Key flags | `--name`, `--resource-group` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI completes successfully and returns JSON, table, or no output depending on the command; verify the next documented check before continuing. |


Verify in `local.settings.json` for local development:

```json
{
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "python"
  }
}
```

> **Note:** Older runtimes (< 4.x) may need `AzureWebJobsFeatureFlags=EnableWorkerIndexing` as a legacy workaround.

---

## 2. 500 Error on All Requests

**Problem:** Every HTTP request to the function app returns a 500 Internal Server Error, regardless of which endpoint you hit.

**Cause:** There is likely an import error or syntax error in `function_app.py` or one of the blueprint files. When the Python worker fails to load the function module, all functions become unavailable.

**Solution:**

1. Check the application logs:
   ```bash
   az functionapp log tail \
      --name $APP_NAME \
      --resource-group $RG
   ```

   | CLI element | Explanation |
   |---|---|
   | Command(s) | `az functionapp log tail` |
   | Key flags | `--name`, `--resource-group` |
   | Variables | `$APP_NAME`, `$RG` |
   | Expected result | Azure CLI completes successfully and returns JSON, table, or no output depending on the command; verify the next documented check before continuing. |


2. Look for `ImportError`, `SyntaxError`, or `ModuleNotFoundError` in the output.

3. If the error is a missing module, check that `requirements.txt` is complete and that remote build is enabled (see issue #3 below).

4. If the error is a syntax error, fix the Python code and redeploy.

5. For local debugging, run `func host start` and check the terminal output for the exact error.

---

## 3. ModuleNotFoundError

**Problem:** The function app crashes with `ModuleNotFoundError: No module named 'some_package'` even though the package is listed in `requirements.txt`.

**Cause:** The deployment did not install Python packages. This typically happens when:

- Remote build was not triggered during deployment
- The `SCM_DO_BUILD_DURING_DEPLOYMENT` setting is not enabled
- Packages with native extensions were built on a different OS (e.g., macOS → Linux)

**Solution:**

For Consumption/Premium/Dedicated plans, ensure remote build is enabled:

```bash
az functionapp config appsettings set \
  --name $APP_NAME \
  --resource-group $RG \
  --settings "SCM_DO_BUILD_DURING_DEPLOYMENT=true" "ENABLE_ORYX_BUILD=true"
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings set` |
| Key flags | `--name`, `--resource-group`, `--settings` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI applies the configuration change; confirm the returned JSON or follow-up query shows the expected value. |


Deploy with remote build flag:

```bash
# Using func CLI
func azure functionapp publish $APP_NAME --python --build remote

# Using az CLI
az functionapp deployment source config-zip \
  --name $APP_NAME \
  --resource-group $RG \
  --src deploy.zip \
  --build-remote true
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp deployment source config-zip` |
| Key flags | `--python`, `--build`, `--name`, `--resource-group`, `--src`, `--build-remote` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI returns provisioning details; confirm the resource name and successful provisioning state before continuing. |


For Flex Consumption apps, prefer the standard `func azure functionapp publish --python` workflow and avoid relying on legacy Kudu-specific app settings.

Verify `requirements.txt` is in the correct location (same directory as `function_app.py`, typically the app root).

---

## 4. Cold Start Timeout

**Problem:** The first request after a period of inactivity takes 10+ seconds or times out entirely.

**Cause:** On the Consumption plan, the function app scales to zero when idle. The first request triggers a cold start, which involves provisioning an instance, starting the Python worker, and loading all dependencies. Python apps with many dependencies can take 3–8 seconds (or longer with heavy packages like `numpy`, `pandas`, or `scikit-learn`).

**Solution:**

| Approach | Details |
|----------|---------|
| Reduce dependencies | Remove unused packages from `requirements.txt` |
| Lazy imports | Move heavy imports inside function bodies |
| Premium plan | Use always-ready instances to eliminate cold starts |
| Keep-warm timer | May reduce cold-start frequency for some workloads, but does not reliably prevent cold starts |
| Increase timeout | Set `functionTimeout` in `host.json` to allow more time |

```json
{
  "functionTimeout": "00:10:00"
}
```

See the [Scaling guide](../../platform/scaling.md) for detailed cold start mitigation strategies.

---

## 5. local.settings.json Not Found

**Problem:** Running `func host start` locally warns about missing `local.settings.json`, or local bindings/settings do not behave as expected.

**Cause:** The `local.settings.json` file does not exist in the current directory. This file is excluded from source control via `.gitignore`, so it is not present after a fresh clone.

**Solution:**

Copy the example file:

```bash
cp local.settings.json.example local.settings.json
```

If no example file exists, create one manually:

```json
{
  "IsEncrypted": false,
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "AzureWebJobsStorage": "UseDevelopmentStorage=true"
  }
}
```

> **Note:** If you set `AzureWebJobsStorage` to `UseDevelopmentStorage=true`, you need Azurite running locally for non-HTTP triggers. For HTTP-only functions, you can use an empty string or the development storage setting.

---

## 6. Azurite Not Running

**Problem:** Functions that use Storage bindings (queue output, blob trigger, timer trigger, Durable Functions) fail locally with a connection error. HTTP triggers may also fail if `AzureWebJobsStorage` is set to `UseDevelopmentStorage=true`.

**Cause:** The local storage emulator (Azurite) is not running, but `AzureWebJobsStorage` is set to `UseDevelopmentStorage=true`.

**Solution:**

Option A — Start Azurite:

```bash
# Install Azurite
npm install -g azurite

# Start Azurite
azurite --silent --location /tmp/azurite --debug /tmp/azurite/debug.log
```

Option B — Use a real Azure Storage connection string:

```json
{
  "Values": {
    "AzureWebJobsStorage": "DefaultEndpointsProtocol=https;AccountName=$STORAGE_NAME;AccountKey=..."
  }
}
```

Option C — For HTTP-only functions, set an empty connection string:

```json
{
  "Values": {
    "AzureWebJobsStorage": ""
  }
}
```

> **Warning:** An empty `AzureWebJobsStorage` only works for HTTP triggers. Timer triggers, queue triggers, Durable Functions, and any function using storage bindings require a valid storage connection.

---

## 7. Route Not Found (404)

**Problem:** A specific endpoint returns 404 even though the function is defined.

**Cause:** Common causes include:

- The route prefix is misconfigured in `host.json`
- The blueprint is not registered in `function_app.py`
- The route is misspelled in the decorator

**Solution:**

1. Check that the blueprint is registered:
   ```python
   # function_app.py
   app = func.FunctionApp()
   app.register_functions(my_bp)  # Is this present?
   ```

2. Check the route prefix in `host.json`:
   ```json
   {
     "extensions": {
       "http": {
         "routePrefix": "api"
       }
     }
   }
   ```

   With `"routePrefix": "api"`, route URLs are `/api/<route>`.

3. Run `func host start` locally — the terminal lists all discovered functions and their URLs.

---

## 8. Permission Denied on Managed Identity

**Problem:** Functions using Managed Identity to access Azure resources fail with `403 Forbidden` or `AuthorizationFailed`.

**Cause:** The Managed Identity does not have the required RBAC role assignment on the target resource.

**Solution:**

```bash
# Check current role assignments
az role assignment list \
  --assignee "<object-id>" \
  --all \
  --output table

# Assign the needed role
az role assignment create \
  --assignee "<object-id>" \
  --role "<role-name>" \
  --scope "<resource-id>"
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az role assignment list`, `az role assignment create` |
| Key flags | `--assignee`, `--all`, `--output`, `--role`, `--scope` |
| Variables | None |
| Expected result | Azure CLI returns provisioning details; confirm the resource name and successful provisioning state before continuing. |


> **Note:** Role assignments can take up to 5 minutes to propagate. Wait and retry before further troubleshooting.

---

## 9. Deployment Succeeds but Old Code Runs

**Problem:** A deployment completes successfully, but the function app still serves old code.

**Cause:** The deployment slot was not swapped, or the function app is running from a cached package.

**Solution:**

```bash
# Restart the function app to clear any caches
az functionapp restart \
  --name $APP_NAME \
  --resource-group $RG

# If using deployment slots, verify you deployed to the correct slot
az functionapp deployment slot list \
  --name $APP_NAME \
  --resource-group $RG
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp restart`, `az functionapp deployment slot list` |
| Key flags | `--name`, `--resource-group` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI returns provisioning details; confirm the resource name and successful provisioning state before continuing. |


---

## 10. Application Insights Shows No Data

**Problem:** Application Insights is configured but no telemetry appears.

**Cause:** The `APPLICATIONINSIGHTS_CONNECTION_STRING` is missing, incorrect, or the sampling settings are too aggressive.

**Solution:**

```bash
# Verify the setting exists
az functionapp config appsettings list \
  --name $APP_NAME \
  --resource-group $RG \
  --query "[?name=='APPLICATIONINSIGHTS_CONNECTION_STRING'].name"
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings list` |
| Key flags | `--name`, `--resource-group`, `--query` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI prints `APPLICATIONINSIGHTS_CONNECTION_STRING` when the setting is present (empty output otherwise); the `--query` projection returns only the name, never the connection-string value. |


Check `host.json` sampling settings — if `maxTelemetryItemsPerSecond` is set very low, telemetry may appear to be missing:

```json
{
  "logging": {
    "applicationInsights": {
      "samplingSettings": {
        "isEnabled": true,
        "maxTelemetryItemsPerSecond": 20
      }
    }
  }
}
```

Data can take 2–5 minutes to appear in Application Insights. Check the **Live Metrics** view for real-time data.

---

## 11. Outbound Requests Fail (VNet Integration)

**Problem:** Functions time out or receive connection errors when calling services that are only accessible inside a VNet (for example, a Private Endpoint database or an internal API).

**Cause:** The function app is not integrated with a VNet, or the VNet integration is not routing the required traffic through the VNet.

**Solution:**

Confirm VNet integration is active:

```bash
az functionapp vnet-integration list \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --output table
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp vnet-integration list` |
| Key flags | `--name`, `--resource-group`, `--output` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI returns the requested resource data; verify names, IDs, status fields, or metric values match the scenario. |


Expected output: one row showing the subnet resource ID. An empty table means VNet integration is not configured — see the [Networking operations guide](../../platform/networking.md) to set it up.

For traffic to private resources, ensure `WEBSITE_VNET_ROUTE_ALL` is set to `1`:

```bash
az functionapp config appsettings list \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --query "[?name=='WEBSITE_VNET_ROUTE_ALL'].value" \
  --output tsv
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings list` |
| Key flags | `--name`, `--resource-group`, `--query`, `--output` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI prints `1` when the setting is enabled (empty output otherwise). `WEBSITE_VNET_ROUTE_ALL` is a non-secret flag, so a scoped single-name value read is safe here; do not use this pattern for names that can hold secrets. |


If the setting is missing or `0`, add it:

```bash
az functionapp config appsettings set \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --settings "WEBSITE_VNET_ROUTE_ALL=1"
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp config appsettings set` |
| Key flags | `--name`, `--resource-group`, `--settings` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI applies the configuration change; confirm the returned JSON or follow-up query shows the expected value. |


Verify DNS resolution from the app (via Kudu console or SSH where available):

```bash
nslookup <private-resource-hostname>
```

Expected result: the hostname resolves to a private IP (for example `10.x.x.x`). If it resolves to a public IP, check the Private DNS Zone link for the VNet.

---

## 12. Function App IP Blocked by Firewall

**Problem:** Functions calling an external service receive `Connection refused` or `403 Forbidden` from the target service. The same call works locally.

**Cause:** The target service has an IP allowlist, and the function app's egress IP is not on it. Function app outbound IPs can change when the app scales or the plan is modified.

**Solution:**

Retrieve the current set of outbound IPs:

```bash
az functionapp show \
  --name "$APP_NAME" \
  --resource-group "$RG" \
  --query "{outboundIpAddresses: properties.outboundIpAddresses, possibleOutboundIpAddresses: properties.possibleOutboundIpAddresses}" \
  --output json
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az functionapp show` |
| Key flags | `--name`, `--resource-group`, `--query`, `--output` |
| Variables | `$APP_NAME`, `$RG` |
| Expected result | Azure CLI returns the requested resource data; verify names, IDs, status fields, or metric values match the scenario. |


Add **all** IPs in `possibleOutboundIpAddresses` to the target service's allowlist — not just the currently active ones, as the active set can rotate.

!!! warning "NAT Gateway for stable egress"
    If you need a single, stable egress IP that does not change as the app scales, attach a NAT Gateway to the VNet integration subnet. See [Networking operations](../../platform/networking.md) for the setup steps.

---

## 13. Private Endpoint DNS Not Resolving

**Problem:** Functions receive `Name or service not known` when calling a resource (for example Cosmos DB or Key Vault) that is configured with a Private Endpoint.

**Cause:** The Private DNS Zone for the resource type is not linked to the VNet used by the function app's VNet integration subnet.

**Solution:**

List Private DNS Zones linked to the VNet:

```bash
az network private-dns link vnet list \
  --resource-group "$RG" \
  --zone-name "privatelink.documents.azure.com" \
  --output table
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az network private-dns link vnet` |
| Key flags | `--resource-group`, `--zone-name`, `--output` |
| Variables | `$RG` |
| Expected result | Azure CLI returns the requested resource data; verify names, IDs, status fields, or metric values match the scenario. |


If no link exists, create one:

```bash
az network private-dns link vnet create \
  --resource-group "$RG" \
  --zone-name "privatelink.documents.azure.com" \
  --name "link-cosmos-vnet" \
  --virtual-network "vnet-prod" \
  --registration-enabled false
```

| CLI element | Explanation |
|---|---|
| Command(s) | `az network private-dns link vnet` |
| Key flags | `--resource-group`, `--zone-name`, `--name`, `--virtual-network`, `--registration-enabled` |
| Variables | `$RG` |
| Expected result | Azure CLI returns provisioning details; confirm the resource name and successful provisioning state before continuing. |


After linking, verify resolution from the app (Kudu console where available):

```bash
nslookup <account-name>.documents.azure.com
```

Expected result: resolves to a `10.x.x.x` address, not a public IP.

See also: [Networking operations](../../platform/networking.md) for the full Private Endpoint setup walkthrough.

## See Also
- [Environment Variables](environment-variables.md)
- [host.json Reference](host-json.md)
- [Observability](../../operations/monitoring.md)
- [Networking Operations](../../platform/networking.md)

## Sources
- [Troubleshoot Python function apps](https://learn.microsoft.com/en-us/azure/azure-functions/recover-python-functions)
- [Stream execution logs](https://learn.microsoft.com/en-us/azure/azure-functions/streaming-logs)
- [Deployment technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies)
- [Python build options](https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options)
- [Python v2 Programming Model (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python)
- [Develop Azure Functions Locally (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local)

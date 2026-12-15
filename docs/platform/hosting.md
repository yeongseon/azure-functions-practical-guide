---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to#configure-deployment-settings
    - type: mslearn
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies
    - type: mslearn
      url: https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts
  diagrams:
    - id: hosting-plans-at-a-glance
      type: flowchart
      source: self-generated
      justification: Illustrative plan-selection heuristic (scale to zero, private networking, existing App Service estate, warm baseline) adapted from the hosting options, Flex Consumption, Premium and networking articles; not a complete capability or SLA test.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
        - https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan
        - https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options
    - id: workflow-flowchart
      type: flowchart
      source: self-generated
      justification: Illustrative hosting-selection workflow with requirement trade-offs (scale to zero, low latency, private networking, one app per plan, existing App Service capacity) adapted from the hosting options, Flex Consumption, Premium and networking articles; Premium keeps a billed warm baseline.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
        - https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan
        - https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options
content_validation:
  status: verified
  last_reviewed: 2026-12-15
  reviewer: agent
  core_claims:
    - claim: "AzureWebJobsStorage supports a connection string or an identity-based connection, including on Flex Consumption."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations#storage-account-connection-setting
      verified: true
    - claim: "Flex deployment storage supports StorageAccountConnectionString, SystemAssignedIdentity, and UserAssignedIdentity authentication independently of the host storage connection."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to#configure-deployment-settings
      verified: true
    - claim: "Windows Consumption and Elastic Premium use Azure Files by default; removing that dependency requires an external package workflow and can limit scaling."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations#create-an-app-without-azure-files
      verified: true
    - claim: "Dedicated plan apps do not have the default Azure Files content-share dependency."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations#create-an-app-without-azure-files
      verified: true
    - claim: "Flex Consumption's worker-only customer-provided container image (OS-level dependencies) is a preview capability, distinct from the complete Function App containers on Premium and Dedicated; during preview it supports Linux amd64 images only, with .NET isolated (.NET 10/11), Python (3.13-3.15), Node.js (24), and Go (1.27), and does not support Durable Functions or the Azure Service Bus extension."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies
      verified: true
---

# Hosting Plans

Choosing a hosting plan is the most important Azure Functions platform decision. It controls scale behavior, cold start profile, networking options, limits, and baseline cost.

!!! info "Scope: classic hosting plans"
    This guide covers Flex Consumption, Consumption, Premium, and Dedicated plans. Azure Container Apps hosting for Azure Functions is a separate hosting model not covered here.

## Prerequisites

Before selecting a plan, align on these inputs with your application and platform teams:

- A latency objective (for example p95 HTTP response target) and whether cold starts are acceptable.
- A traffic profile (steady, bursty, batch, or unpredictable) with expected baseline and peak concurrency.
- Networking and security requirements, including VNet integration, private endpoints, and egress controls.
- Runtime and operating-system constraints (Linux/Windows support and language stack requirements).
- Execution characteristics such as average duration, maximum duration, and trigger model.
- Cost model preference (pure consumption, warm baseline, or fixed-capacity reservation).

!!! note "Validation first"
    Hosting choice is not just a pricing decision. Validate scale, networking, and timeout behavior in a staging environment before production rollout.

## Portal Walkthrough

This section shows portal blades illustrating hosting plan behavior for a live Function App (Consumption Y1, Korea Central). PII is masked.

### Function App Overview

[Observed] The **Overview** blade shows the **App Service Plan** link as `KoreaCentralLinuxDynamicPlan (Y1: 0)`. The **Operating System** is Linux and the **Runtime version** is `4.1048.200.26180`. A migration banner warns that Linux Consumption will reach EOL on September 30, 2028:

![Function App Overview showing plan type and runtime details](../assets/operations/overview/01-function-app-overview.png)

[Inferred] The `(Y1: 0)` suffix confirms Consumption tier with 0 always-on instances. The dynamic plan name is auto-generated by Azure. For production decision-making, verify the plan tier from the App Service plan blade rather than relying on the plan name alone.

### App Service Plan Blade

[Observed] The **App Service plan** blade shows **Pricing plan: Y1**, **Instance Count: 0**, **Operating System: Linux**, **Location: Korea Central**, and **Zone redundant: Disabled**:

![App Service plan blade showing Y1 Consumption with 0 instances](../assets/operations/hosting/01-app-service-plan.png)

[Inferred] Instance Count 0 confirms scale-to-zero behavior, which is a defining characteristic of Consumption. Zone redundancy is not available on Consumption — consider Premium (EP) or Dedicated for zone-redundant deployments. The plan details directly map to the hosting plan comparison table below.

### Scale-out interpretation

The earlier Portal example's configured value of 200 must not be interpreted as a Linux Consumption platform ceiling. Current Learn lists **Windows Consumption: 200; Linux Consumption: 100** per app. A Portal control or historical capture is not proof of service capacity. Use the shared [Platform Limits](../reference/platform-limits.md#hosting-plan-comparison) for OS/region ceilings and distinguish these from an app's configured cap.

## Main Content

### Hosting plans at a glance

Azure Functions supports four main hosting models:

| Plan | Best for | Scale profile | Cold start profile |
|---|---|---|---|
| Consumption | Bursty, lower-cost serverless workloads | 0 to platform limit | Present after idle |
| Flex Consumption | New serverless apps needing VNet + high scale | 0 to high scale ceiling, per-function scaling | Reduced with always-ready |
| Premium | Low-latency, enterprise integration | Elastic with warm baseline | Eliminated for warm baseline |
| Dedicated (App Service Plan) | Predictable, fixed-capacity workloads | Manual/autoscale by plan rules | None (always on) |

!!! tip "Decision rule"
    Start with Flex Consumption for most new serverless workloads, then choose Premium when you need permanently warm behavior and advanced App Service premium features.

> **Hosting limits source review**: 2026-10-25 (official-source/static only) | **Primary source**: [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale). See the shared [Platform Limits](../reference/platform-limits.md); this is not a new deployment validation.
>
> Key values subject to change: Flex Consumption max instances, function timeout defaults/maximums, Linux Consumption retirement timeline, deployment slot support, Kudu/SCM availability, private endpoint and VNet integration support, scale behavior by trigger type.

<!-- diagram-id: hosting-plans-at-a-glance -->
```mermaid
flowchart TD
    accTitle: Hosting plan requirements decision flow
    accDescr: When scale-to-zero is required, private networking leads to Flex Consumption; without private networking, Flex is the default candidate and Consumption is reserved for legacy needs. Without scale-to-zero, existing App Service estate leads to Dedicated; otherwise warm baseline requirements lead to Premium or Dedicated or Premium. These are selection heuristics, not a complete capability test.
    A(["Workload Requirement"])
    B{"Scale to zero<br/>required?"}
    C{"Private networking<br/>required?"}
    D{"Existing App Service<br/>estate?"}
    E(["Flex by default;<br/>Consumption for legacy needs"])
    F(["Flex Consumption"])
    G(["Dedicated"])
    H{"Low-latency warm<br/>baseline needed?"}
    I(["Premium"])
    J(["Dedicated or Premium"])
    A --> B
    B -->|Yes| C
    B -->|No| D
    C -->|No| E
    C -->|Yes| F
    D -->|Yes| G
    D -->|No| H
    H -->|Yes| I
    H -->|No| J
    %% Layout-only links tier alternatives; they add no decisions or semantic arrows.
    E ~~~ F
    F ~~~ D
    G ~~~ H
    I ~~~ J
    classDef baseNeutral fill:#f2f4f8,stroke:#707e93,stroke-width:1.5px,color:#14202e;
    class A,B,C,D,E,F,G,H,I,J baseNeutral;
    linkStyle default stroke-width:2px;
```

**Takeaway:** Follow the Yes/No labels to a candidate plan, then check the plan/OS capability matrix and workload constraints below; this is a selection heuristic, not a guarantee of latency or compatibility.

### Consumption plan (classic)

Consumption is the original serverless model.

Treat Linux Consumption as a legacy/migration track: it retires on **September 30, 2028**, receives no new language versions, and Python cannot use Windows Consumption instead. Use the [runtime support and migration decision path](../reference/platform-limits.md#runtime-support-and-linux-consumption-migration) before selecting a tutorial. Windows Consumption is not affected by this Linux retirement.

#### Key characteristics

- Scale to zero when idle.
- Billed per execution and execution resources.
- No VNet integration.
- Typical default function timeout: **5 minutes**, maximum **10 minutes**.

#### Design trade-offs

Use Consumption when:

- traffic is sporadic,
- private networking is not required,
- and occasional cold starts are acceptable.

Avoid Consumption when you require private-only backend access or strict latency SLOs.

### Flex Consumption plan

Flex Consumption combines serverless economics with modern networking and scaling controls.

#### Key characteristics

- Scale to zero when idle.
- Per-function (or function-group) scaling model.
- Supports VNet integration and private endpoints.
- One Function App per plan.
- Linux-based runtime model.

#### Critical platform facts

- **No Kudu/SCM site** is available.
- **Host storage supports a connection string or managed identity**; managed identity is recommended, not a Flex-only requirement. Shared Key must be allowed for an account-key connection string. See [storage authentication and restrictions](storage-connectivity.md#2-authentication-vs-network-two-independent-axes).
- **Deployment storage is separate**: `functionAppConfig.deployment.storage` selects the Blob container and its authentication method. Changing `AzureWebJobsStorage` does not change deployment authentication or trigger/binding connections. Flex does not use a classic Azure Files content share or `WEBSITE_RUN_FROM_PACKAGE`.
- Blob trigger must use **Event Grid source** on Flex; standard polling blob trigger is not supported.
- Default function timeout is **30 minutes**; maximum is **unbounded**.

#### Flex memory profiles

At creation time, you choose an instance memory size profile (for example 512 MB, 2048 MB, 4096 MB). This choice affects throughput density and cost.

#### Always-ready behavior

Flex supports always-ready instances per function group to reduce startup latency while retaining scale-to-zero for non-baseline traffic.

#### Deployment model: code package (GA) vs. worker-only container (preview)

Flex Consumption's default and only generally available deployment model is **code-package deployment**: you build and zip your project, Azure stores the package in a Blob container (`functionAppConfig.deployment.storage`), and the platform mounts it as read-only `wwwroot`. See [Package configuration by plan and OS](../operations/deployment.md#package-configuration-by-plan-and-os).

!!! warning "Preview: worker-only container image"
    Flex Consumption also supports a **customer-provided container image** so an app can add OS-level dependencies (native libraries, fonts, drivers) beyond what the language package manager provides. This capability is **in preview**; Preview capabilities can change.

    This is a different image contract from the complete Function App containers used on Premium or Dedicated:

    | | Flex Consumption container (preview) | Premium / Dedicated custom container |
    |---|---|---|
    | Image contains | Application, **one** supported language worker, language/application dependencies, OS packages | Functions host, worker, app, and dependencies (built from a classic Functions base image) |
    | Functions host | Supplied, operated, and patched by Azure **outside** the image | Included **inside** your image; you own host updates |
    | Supported languages during preview | .NET isolated (.NET 10/11), Python (3.13-3.15), Node.js (24), Go (1.27) only | Any language with a published Functions base image |
    | Supported architecture during preview | Linux `amd64` only | Not the Flex preview contract; verify architecture support for the selected plan and image |
    | Unsupported trigger/extension features during preview | Durable Functions, Azure Service Bus extension | Not the Flex preview contract; verify feature support for the selected plan, runtime, and extension |
    | Resource shape | `functionAppConfig.deployment.storage.type: Registry` | Standard container-image site configuration |

    Additional preview limitations for the Flex Consumption container image: no availability-zone support, no supported developer experience for running or testing the container image locally, and no Azure Monitor metrics experience in the Azure portal.

    Do not reuse classic Functions base-image startup settings (`FUNCTIONS_WORKER_RUNTIME`, `FUNCTIONS_EXTENSION_VERSION`, platform endpoint configuration baked into the image): the platform injects worker connection details for you, and Microsoft Learn says not to add these settings to a container-image Flex app. The container image still places the function application at `/home/site/wwwroot` (configured via the app setting `AzureWebJobsScriptRoot=/home/site/wwwroot`); the preview replaces the package-based deployment mechanism, not the `wwwroot` path itself. For the full configuration and Dockerfile guidance, see [Use OS-level dependencies via containers with Azure Functions Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies) (official, preview). This guide does not provide a tutorial for the container preview path; use the official docs for hands-on steps.

### Premium plan

Premium (Elastic Premium) is designed for consistently low latency and enterprise workloads.

#### Key characteristics

- Instances are **permanently warm** at configured minimum count.
- Elastic scale beyond baseline.
- Supports VNet integration, private endpoints, and advanced App Service capabilities.
- Configurable unbounded execution timeout, subject to scale-in and platform-update interruption; not an uninterrupted-run guarantee.

#### Premium is a fit when

- cold start must be eliminated,
- private networking is mandatory,
- long-running executions are expected,
- and you need features like always-warm baseline instances.

### Dedicated plan (App Service Plan)

Dedicated runs Functions on pre-provisioned App Service compute.

#### Key characteristics

- Fixed VM allocation (you pay regardless of invocation volume).
- Full App Service plan capabilities.
- Manual/autoscale rules at App Service layer.
- Suitable for shared hosting with existing web workloads.

#### Dedicated is a fit when

- you already operate App Service capacity,
- predictable fixed spend is preferred,
- and always-on behavior is required.

### Capability matrix

| Capability | Consumption | Flex Consumption | Premium | Dedicated |
|---|---|---|---|---|
| Scale to zero | Yes | Yes | No | No |
| VNet integration | No | Yes | Yes | Yes |
| Inbound private endpoint | No | Yes | Yes | Yes |
| Deployment slots | 2 total (including production; current Learn has no Windows-only restriction) | Not supported | 3 total including production | Staging support/count varies by SKU; see shared reference |
| Kudu/SCM | Yes | No | Yes | Yes |
| Apps per plan | Multiple | One | Multiple | Multiple |
| Host storage authentication (Functions v4) | Connection string or identity; Linux remote-build caveat | Connection string or identity (recommended) | Connection string or identity | Connection string or identity |
| Azure Files content share | Default on Windows; Linux deployment-specific | None; separate Blob deployment container | Default; secret-based connection | No default dependency |

For instance ceilings, runtime restrictions, slot counting conventions, and configured caps, use [Platform Limits](../reference/platform-limits.md). Python is Linux-only; Flex is Linux-only and requires .NET isolated rather than in-process. Premium region/OS constraints and Dedicated SKU limits cannot be inferred from a generic “Yes” capability cell.

Host identity support does not make content-share authentication identity-based. For Classic Consumption/Elastic Premium Azure Files exceptions, Linux Consumption remote-build restrictions, and endpoint reachability, use the [Storage Connectivity plan matrix](storage-connectivity.md#6-hosting-plan-differences). For OS-specific package settings, use the existing [deployment mechanism matrix](../operations/deployment.md#package-configuration-by-plan-and-os).

!!! note "Storage verification boundary — 2026-10-25"
    The storage authentication statements and rows above were checked against Microsoft Learn's [storage considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations), [connection guidance](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections), and [Flex deployment settings](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to#configure-deployment-settings). This is official-reference/static verification only, not a new Azure deployment test. The existing Consumption Portal walkthrough above does not prove Flex authentication behavior.

### Timeout reference (design-time)

Use the shared [hosting-plan comparison](../reference/platform-limits.md#hosting-plan-comparison) for timeout defaults and maximums, and [Execution Timeout](../reference/platform-limits.md#execution-timeout) for configuration and interruption qualifications. Compare the longest expected invocation with those boundaries before selecting a plan.

!!! note
    Unbounded execution does not prevent platform-update or scale-in interruption. HTTP responses still have platform front-end constraints independent of background function timeout. See [timeout qualifications](../reference/platform-limits.md#execution-timeout) and design long-running HTTP operations using async patterns.

### Cost comparison (relative)

The table below is conceptual and should be validated with the Azure Pricing Calculator for your region and workload.

| Plan | Idle cost profile | Burst cost profile | Steady-state cost profile | Cost predictability |
|---|---|---|---|---|
| Consumption | Very low | Can increase rapidly with high execution volume | Can become less efficient than warm plans at high sustained traffic | Low to medium |
| Flex Consumption | Low with optional always-ready baseline | Efficient burst handling with per-function scaling | Moderate; depends on memory profile and always-ready count | Medium |
| Premium | Baseline cost always present | Incremental during burst above warm baseline | Often efficient for high sustained workloads needing low latency | Medium to high |
| Dedicated | Fixed regardless of invocation count | Usually unchanged unless autoscale adds workers | Predictable if workload is stable | High |

### CLI examples (plan creation/selection)

Use long-form flags only.

```bash
# Consumption Function App
az functionapp create \
  --resource-group "$RG" \
  --name "$APP_NAME" \
  --storage-account "$STORAGE_NAME" \
  --consumption-plan-location "$LOCATION" \
  --runtime node \
  --functions-version 4
```

| Command/Parameter | Purpose |
| --- | --- |
| `az functionapp create` | Create the function app. |
| `--resource-group` | Resource group that contains the resource. |
| `--name` | Name of the target resource. |
| `--storage-account` | Storage account backing the function app. |
| `--consumption-plan-location` | Region for the Consumption plan. |
| `--runtime` | Language runtime stack. |
| `--functions-version` | Azure Functions runtime major version. |

```bash
# Flex Consumption Function App
az functionapp create \
  --resource-group "$RG" \
  --name "$APP_NAME" \
  --storage-account "$STORAGE_NAME" \
  --flexconsumption-location "$LOCATION" \
  --runtime python \
  --runtime-version 3.12
```

| Command/Parameter | Purpose |
| --- | --- |
| `az functionapp create` | Create the function app. |
| `--resource-group` | Resource group that contains the resource. |
| `--name` | Name of the target resource. |
| `--storage-account` | Storage account backing the function app. |
| `--flexconsumption-location` | Region for the Flex Consumption plan. |
| `--runtime` | Language runtime stack. |
| `--runtime-version` | Runtime language version. |

```bash
# Premium plan + Function App
az functionapp plan create \
  --resource-group "$RG" \
  --name "$PLAN_NAME" \
  --location "$LOCATION" \
  --sku EP1 \
  --is-linux

az functionapp create \
  --resource-group "$RG" \
  --name "$APP_NAME" \
  --plan "$PLAN_NAME" \
  --storage-account "$STORAGE_NAME" \
  --runtime dotnet-isolated \
  --functions-version 4
```

| Command/Parameter | Purpose |
| --- | --- |
| `az functionapp plan create` | Create the hosting plan for the function app. |
| `--resource-group` | Resource group that contains the resource. |
| `--name` | Name of the target resource. |
| `--location` | Azure region. |
| `--sku` | Pricing/SKU tier. |
| `--is-linux` | Create the plan on Linux. |
| `az functionapp create` | Create the function app. |
| `--resource-group` | Resource group that contains the resource. |
| `--name` | Name of the target resource. |
| `--plan` | Hosting plan for the app. |
| `--storage-account` | Storage account backing the function app. |
| `--runtime` | Language runtime stack. |
| `--functions-version` | Azure Functions runtime major version. |

#### CLI inspection examples with output

```bash
# Show plan details
az functionapp plan show \
  --resource-group "$RG" \
  --name "$PLAN_NAME" \
  --output json
```

| Command/Parameter | Purpose |
| --- | --- |
| `az functionapp plan show` | Show details of a function app hosting plan. |
| `--resource-group` | Resource group that contains the resource. |
| `--name` | Name of the target resource. |
| `--output` | Output format. |

Example output (PII masked):

```json
{
  "id": "/subscriptions/<subscription-id>/resourceGroups/rg-functions-demo/providers/Microsoft.Web/serverfarms/plan-demo-functions",
  "name": "plan-demo-functions",
  "resourceGroup": "rg-functions-demo",
  "location": "koreacentral",
  "kind": "linux",
  "sku": {
    "name": "EP1",
    "tier": "ElasticPremium",
    "size": "EP1",
    "capacity": 1
  },
  "reserved": true,
  "numberOfWorkers": 1,
  "status": "Ready"
}
```

```bash
# List Function Apps in a resource group
az functionapp list \
  --resource-group "$RG" \
  --output table
```

| Command/Parameter | Purpose |
| --- | --- |
| `az functionapp list` | List function apps in a resource group. |
| `--resource-group` | Resource group that contains the resource. |
| `--output` | Output format. |

Example output (PII masked):

```text
Name                    Location      State    ResourceGroup
----------------------  ------------  -------  -------------------
func-demo-api           koreacentral  Running  rg-functions-demo
func-demo-jobs          koreacentral  Running  rg-functions-demo
func-demo-ingest        koreacentral  Stopped  rg-functions-demo
```

### Hosting decision workflow

1. Decide if scale-to-zero is required.
2. Decide if private networking is required.
3. Decide if cold-start elimination is required.
4. Decide if one-app-per-plan (Flex) is acceptable.
5. Validate timeout requirements against plan limits.

If you need both serverless cost behavior and private networking, Flex is usually the first candidate.

#### Workflow flowchart

<!-- diagram-id: workflow-flowchart -->
```mermaid
flowchart TD
    accTitle: Hosting selection workflow and requirement trade-offs
    accDescr: Workload requirements branch on scale-to-zero, strict latency, private networking, one app per plan and existing App Service capacity. All Yes and No outcomes remain. The scale-to-zero path to Premium is a requirement trade-off: Premium keeps a billed warm baseline and does not scale to zero.
    A(["Start: Define<br/>workload requirements"])
    B{"Need<br/>scale-to-zero?"}
    C{"Need strict<br/>low latency?"}
    D{"Need VNet/<br/>private endpoints?"}
    E(["Flex by default;<br/>Consumption for legacy needs"])
    F{"Accept one app<br/>per plan?"}
    G(["Choose Flex Consumption"])
    H(["Choose Premium"])
    I{"Have existing<br/>App Service capacity?"}
    J(["Choose Dedicated"])
    K(["Choose Premium or Dedicated<br/>by cost model"])
    A --> B
    B -->|No| C
    B -->|Yes| D
    D -->|No| E
    D -->|Yes| F
    F -->|Yes| G
    F -->|No| H
    C -->|Yes| H
    C -->|No| I
    I -->|Yes| J
    I -->|No| K
    %% Layout-only links tier alternatives; they add no decisions or semantic arrows.
    C ~~~ D
    E ~~~ F
    G ~~~ H
    H ~~~ I
    J ~~~ K
    classDef baseNeutral fill:#f2f4f8,stroke:#707e93,stroke-width:1.5px,color:#14202e;
    class A,B,C,D,E,F,G,H,I,J,K baseNeutral;
    linkStyle default stroke-width:2px;
```

**Takeaway:** These choices are candidates, not a guarantee that every earlier requirement is satisfied. The scale-to-zero → private networking → no one-app-per-plan path reaches Premium only if you relax scale-to-zero: [Premium retains at least one billed instance](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan#billing). If scale-to-zero is non-negotiable, revisit that trade-off rather than treating Premium as a match.

### Troubleshooting matrix

| Symptom | Likely Cause | Validation Path |
|---|---|---|
| Cold start exceeding SLA | Consumption plan idle deallocation | Review invocation gap and first-request latency metrics; consider Flex always-ready or Premium warm instances |
| VNet-dependent calls fail on startup | Plan does not support required private networking path | Verify plan capability matrix, check networking configuration, then move to Flex/Premium/Dedicated as needed |
| Blob-trigger function not firing on Flex | Blob trigger source not configured for Event Grid | Validate trigger configuration and storage event subscription wiring |
| Deployment diagnostics missing on Flex | Expectation of Kudu/SCM availability | Confirm Flex platform constraints; use deployment logs and Application Insights telemetry |
| Unbounded execution assumed for HTTP request | Confusion between function timeout and HTTP front-end limits | Validate HTTP behavior with async pattern and durable orchestration approach |
| Premium costs unexpectedly high | Warm instance baseline set above actual need | Inspect minimum instance settings versus real traffic baseline and reduce warm capacity where safe |

### Anti-patterns

- Choosing Consumption, then requiring private-only data paths later.
- Choosing Dedicated for highly sporadic workloads.
- Ignoring Flex one-app-per-plan constraint in multi-app tenancy designs.
- Assuming Kudu is available on Flex.

!!! tip "Language Guide"
    For Python-specific deployment nuances on each plan, see [Python Runtime](../language-guides/python/python-runtime.md).

## Advanced Topics

### Plan migration strategies

Use migration as a controlled rollout, not a same-day in-place switch:

Start with the shared [migration decision path](../reference/platform-limits.md#runtime-support-and-linux-consumption-migration) and official [Consumption-to-Flex assessment](https://learn.microsoft.com/en-us/azure/azure-functions/migration/migrate-plan-consumption-to-flex). Flex migration creates a new app; check runtime, region, slots, certificates, and trigger compatibility before provisioning or redirecting traffic.

1. Baseline current latency, error rate, and concurrency under representative load.
2. Provision target plan in parallel with matching app settings and identities.
3. Deploy the same artifact, then run synthetic and replay tests.
4. Shift traffic gradually (for example by route or percentage) and observe key indicators.
5. Keep rollback path ready until stability is validated over at least one peak cycle.

### Flex memory profile selection guide

Use these selection heuristics:

- Start with 2048 MB for mixed trigger production workloads unless profiling shows a lower or higher requirement.
- Use 512 MB for lightweight handlers with small dependency footprints.
- Use 4096 MB for CPU-intensive transforms, larger runtime dependencies, or memory-heavy bindings.
- Re-evaluate profile choice after observing p95 duration, worker restarts, and memory pressure trends.

### Multi-app vs single-app design in Premium

Premium supports multiple Function Apps per plan, which enables density but introduces tenancy choices:

- Multi-app-per-plan is efficient when apps have aligned scaling behavior and shared ownership.
- Single-app-per-plan improves isolation for compliance, release independence, and noisy-neighbor control.
- Separate plans are recommended when one workload is highly bursty and another is latency critical.

### Cost estimation formulas (conceptual)

Use conceptual formulas to compare plan behavior before detailed calculator modeling:

- Consumption monthly cost ~= execution_count * execution_unit_price + execution_gb_seconds * gb_second_price
- Flex monthly cost ~= variable_execution_cost + always_ready_instance_hours * instance_hour_price
- Premium monthly cost ~= warm_instance_count * hours_per_month * instance_hour_price + burst_scale_cost
- Dedicated monthly cost ~= worker_count * hours_per_month * worker_hour_price

## Language-Specific Details

- [Python hosting and runtime guidance](../language-guides/python/python-runtime.md)
- [Python platform limits and sizing considerations](../language-guides/python/platform-limits.md)
- [Node.js language guide landing page](../language-guides/nodejs/index.md)
- [Java language guide landing page](../language-guides/java/index.md)
- [.NET language guide landing page](../language-guides/dotnet/index.md)

## See Also

- [Architecture](architecture/index.md)
- [Scaling](scaling.md)
- [Platform Limits](../reference/platform-limits.md) — Shared OS/region/SKU-qualified quotas and runtime support
- [Networking](networking.md)
- [Security](security.md)
- [Storage Connectivity](storage-connectivity.md) — Host, deployment, content, and binding authentication boundaries
- [Deployment Scenarios](deployment-scenarios.md) — Cross-plan comparison of VNet, PE, identity, and deployment patterns

## Sources

- [Microsoft Learn: Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
- [Microsoft Learn: Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)
- [Microsoft Learn: Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan)
- [Microsoft Learn: App Service plan](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans)
- [Microsoft Learn: Azure Functions networking options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options)
- [Microsoft Learn: Storage considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations)
- [Microsoft Learn: Configure connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections)
- [Microsoft Learn: Configure Flex deployment settings](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to#configure-deployment-settings)
- [Microsoft Learn: Deployment slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots)
- [Microsoft Learn: Supported languages](https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages)
- [Microsoft Learn: Consumption-to-Flex migration](https://learn.microsoft.com/en-us/azure/azure-functions/migration/migrate-plan-consumption-to-flex)

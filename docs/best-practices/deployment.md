---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments
  diagrams:
    - id: recommended-rollback-order
      type: flowchart
      source: self-generated
      justification: Illustrative release-validation and guarded recovery decisions; the ordering is this guide's recommendation, not an automatic platform rollback algorithm.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies
        - https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments
    - id: recommended-rollback-order-2
      type: flowchart
      source: self-generated
      justification: Illustrative incident recovery decisions with verified slot contents, retained artifacts and scoped configuration recovery; not an Azure-executed recovery trace.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies
        - https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments
    - id: post-deploy
      type: flowchart
      source: self-generated
      justification: Illustrative plan-specific package deployment and validation choices; promotion and recovery are pipeline decisions, not universal slot operations.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies
        - https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push
content_validation:
  status: verified
  last_reviewed: 2026-09-11
  reviewer: agent
  core_claims:
    - claim: "Run-from-package 배포는 패키지를 읽기 전용으로 마운트해 배포 중 파일 변이를 줄인다."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push
      verified: true
    - claim: "Flex Consumption uses managed package deployment, not the classic Kudu console or ZIP deployment API; an scm-hosted deployment endpoint is not a Kudu diagnostic surface."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies
      verified: true
    - claim: "Consumption 플랜의 배포 슬롯은 프로덕션을 포함해 총 2개까지만 지원된다."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies
      verified: true
    - claim: "Flex RollingUpdate drains and replaces instances in batches, requires backward-compatible changes, and provides no separate canary environment or built-in update completion signal."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates
      verified: true
    - claim: "WEBSITE_RUN_FROM_PACKAGE=1 is supported for local-package deployment on Windows Consumption, Premium, and Dedicated, not Linux Consumption or Flex Consumption."
      source: https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push
      verified: true
---

# Deployment Best Practices

This guide describes safe deployment patterns for Azure Functions by hosting plan, trigger model, and rollback requirements. It focuses on immutable artifacts, release validation, and operational guardrails that prevent runtime regressions.

!!! tip "Operations baseline"
    Start with [Operations: Deployment](../operations/deployment.md) for command-level procedures, then apply the controls here to reduce release risk.

## Why This Matters

Choose the deployment method that matches plan capabilities. Incorrect method selection is a common cause of failed releases.

| Plan | Preferred methods | Avoid | Why this matters |
|---|---|---|---|
| Windows Consumption (Y1) | ZIP deploy + local package (`1`) | Mutable in-place edits | Package mounts read-only |
| Linux Consumption (Y1) | Remote build or uploaded artifact URL | Local-package value `1` | Package configuration is URL-based, not the Windows local-package mode |
| Flex Consumption (FC1) | Supported tooling with managed package deployment (OneDeploy) | Classic Kudu console/ZIP API assumptions | Deployment storage uses `functionAppConfig.deployment.storage`, not a package app setting |
| Premium (EP) | ZIP deploy + run-from-package, slots | Direct edits in production slot | Supports staging and swap with warm capacity |
| Dedicated | ZIP deploy + run-from-package, slots, Kudu/SCM, remote build where needed | Ad-hoc server-side edits after release | Drift between instances and slots creates non-reproducible incidents |

??? info "Plan capability checkpoint"
    - Windows Y1 supports deployment slots but only **2 total including production**; Linux Y1 has no slots.
    - FC1 does **not** support deployment slots or a classic Kudu console. Its tool-managed deployment endpoint is not a Kudu diagnostic surface.
    - EP and Dedicated support full slot workflows.

## Portal Walkthrough

This section shows the Deployment Center blade for a live Function App (Consumption Y1, Korea Central). PII is masked.

### Deployment Center Blade

[Observed] The **Deployment Center** blade shows the current deployment source configuration. The **Source** dropdown is set to "Select a code source", indicating no CI/CD pipeline is connected. An info banner warns that the production slot is not recommended for setting up CI/CD:

![Deployment Center blade showing source selection](../assets/operations/deployment/01-deployment-center.png)

[Inferred] For production workloads, configure a deployment source (GitHub Actions, Azure DevOps, etc.) and use deployment slots when available (Premium/Dedicated plans). On Consumption (Y1), deployment slots (2 total including production) are available on Windows only — Linux Consumption does not support slots. On Flex Consumption, deployment slots are not available — use CI/CD pipeline-based deployment with `func azure functionapp publish` instead.

### Deployment Slots Blade

[Observed] The **Deployment slots** blade shows "No slots have been added." with an **Add slot** button. The toolbar includes **Swap** and **Logs** options for slot management:

![Deployment slots blade showing no slots configured](../assets/operations/deployment-slots/01-deployment-slots.png)

[Inferred] Deployment slot support on Consumption (Y1) is Windows-only (2 total including production). Linux Consumption does not support slots. For Premium/Dedicated, more slots are supported on both OS types. On Flex Consumption, this blade is not applicable — use CI/CD pipeline-based deployment instead.

## Recommended Practices

### Prefer plan-compatible immutable package deployment

Run-from-package mounts a built artifact as a read-only package. This removes in-place mutation risk; during a rolling update, old and new immutable package versions can still coexist until instance turnover completes.

Use the shared [package matrix](../operations/deployment.md#package-configuration-by-plan-and-os) for exact setting and read-only behavior by plan/OS, and the [Flex storage and diagnostics procedure](../operations/deployment.md#flex-consumption-deployment-specifics) instead of a Kudu path. Remote-build requests must not force `WEBSITE_RUN_FROM_PACKAGE`, even on Premium/Dedicated. For an existing Linux Y1 app, follow the [read-only precheck](../operations/deployment.md#package-configuration-precheck-read-only) and [migration/recovery precautions](../operations/deployment.md#existing-linux-consumption-package-changes), not an unconditional settings update.

### Operational benefits

- Prevents partial file copy states during rollout.
- Keeps deployed code immutable across scale-out events.
- Simplifies rollback to a known artifact version.
- Reduces "works on one instance only" drift.

!!! warning "Not an incident mitigation"
    Do not enable `WEBSITE_RUN_FROM_PACKAGE=1` or change `FUNCTIONS_WORKER_RUNTIME` as a generic repair. First capture the plan, OS, runtime, deployment method, current settings, and pre-release known-good state using the [deployment failure playbook](../troubleshooting/playbooks/deployment-failures.md#4-what-to-check-first). The value `1` applies to local-package deployments on Windows Consumption, Premium, and Dedicated. Linux Consumption uses a package URL; Flex runs from a package by default and uses `functionAppConfig` for runtime/deployment storage, not this app setting. Do not force a package setting when requesting remote build. Restore only demonstrated drift through the existing supported workflow, accounting for restarts and in-flight execution interruption, then validate host readiness, function discovery, and trigger execution.

    This safeguard and its added core claim were verified against [Microsoft Learn package guidance](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push) and the [deployment technologies reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies) on 2026-10-25 by source review only. No CLI/live Azure execution was performed; the existing page-wide review date above is retained, not presented as a new full-page validation.

!!! warning "Mutable deployment anti-pattern"
    Deploying without run-from-package can produce inconsistent behavior when trigger listeners restart while files are changing. For event-driven apps, this can surface as duplicate or missed processing windows.

### Slot strategy by plan

Slot usage must match plan limits and trigger behavior.

### Windows Consumption (Y1)

- Maximum of two slots total (production + one non-production).
- Use a single `staging` slot for smoke test then swap.
- Keep storage and secret source settings slot-sticky when values differ by environment.

### Flex Consumption (FC1)

- No slots; choose default `Recreate` or opt-in `RollingUpdate` for the production app, independently of the package deployment method.
- Validate release in an isolated FC1 app before production publish. Rolling updates do not provide a separate staging environment or percentage-based canary routing.

### Release strategy decision table

| Strategy | Choose when | Invocation and cutover tradeoff | Recovery |
| --- | --- | --- | --- |
| Flex basic deployment (`Recreate`, default) | Brief interruption is acceptable, or incompatible versions must not coexist | Restarts all live/draining instances; in-flight invocations are terminated and availability drops during restart | Redeploy retained known-good package; restore only proven configuration drift |
| Flex `RollingUpdate` | Old/new code, messages, schemas and configuration can coexist | Platform-managed batches stop accepting new events while draining; old/new versions overlap. Single-instance apps can still have brief downtime | Another site update with prior code/configuration, not an atomic undo |
| Separate Flex preproduction / blue-green apps | Need isolated validation; for blue-green, independently managed HTTP routing | Preproduction alone does not switch traffic. Blue-green needs an external router and explicit non-HTTP trigger ownership; extra apps/capacity and dependencies to manage | Route HTTP back only if the old app is healthy and compatible; reconcile trigger ownership and state separately |
| Premium / Dedicated slot swap | Need built-in staging, prewarming and supported swap | Warm staged release then switch routing; currently executing functions can terminate, so swaps are not an unconditional zero-downtime guarantee | Swap back only with verified prior contents and safe sticky settings |

!!! warning "Availability and completion are conditional"
    Source review on 2026-10-25 found that the [Flex plan page](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan#zero-downtime-deployments) still labels rolling updates **public preview**, while [site update guidance](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates#rolling-update-strategy-considerations) distinguishes GA regions from regions still rolling out. Confirm target-region availability and support expectations before adoption; do not infer global GA from the CLI command's GA label. A single-instance app can have downtime, and replacement scale-out is not guaranteed before the next drain interval. Platform readiness is not proof that every invocation or durable business operation completed.

Use the [Flex update procedure](../operations/deployment.md#flex-site-update-strategy) for version requirements, draining limits and configuration, and the [recovery acceptance criteria](../operations/deployment.md#flex-update-and-rollback-acceptance-criteria) for observable outcomes.

??? note "Source-review scope"
    The decision table and added rolling-update core claim were checked against Microsoft Learn on 2026-10-25, not tested in live Azure. The historical page-wide review date is unchanged.

### Premium and Dedicated

- Use at least `staging` and optionally `preprod` slots.
- Warm slot before swap and run trigger-aware smoke tests.
- Consider swap-back first only after verifying the previous release remains in the other slot and its settings, including sticky settings, are safe.

| Plan | Slot support | Maximum slots | Swap support | Warm-up strategy support |
|---|---|---|---|---|
| Windows Consumption (Y1) | Yes | 2 total including production | Yes | Limited; validate quickly on single staging slot |
| Linux Consumption (Y1) | No | Not applicable | Not applicable | Validate in an isolated app before direct deployment |
| Flex Consumption (FC1) | No | Not applicable | Not applicable | Isolated app for validation; optional rolling updates for production replacement, not slot warm-up |
| Premium (EP) | Yes | Multiple (SKU-dependent) | Yes | Strong; pre-warm instances and run trigger-aware smoke tests |
| Dedicated | Yes | Multiple (plan capacity-dependent) | Yes | Strong; warm slot and validate before cutover |

### Slot-sticky settings (minimum set)

Mark these as slot settings when values differ between staging and production:

- `AZURE_FUNCTIONS_ENVIRONMENT`
- Connection strings and endpoint URIs
- Key Vault reference targets
- Feature flags controlling trigger enablement
- Any test-only dependency endpoints

```bash
az functionapp config appsettings set \
    --resource-group "<resource-group>" \
    --name "<app-name>" \
    --slot "staging" \
    --slot-settings AZURE_FUNCTIONS_ENVIRONMENT=Staging
```
| Command/Parameter | Purpose |
| --- | --- |
| `az functionapp config appsettings set` | Add or update application settings on the function app. |
| `--resource-group` | Resource group that contains the resource. |
| `--name` | Name of the target resource. |
| `--slot` | Deployment slot name. |
| `--slot-settings` | Slot-specific (sticky) application settings. |

### CI/CD pipeline design for Functions

Use repository-driven pipelines (GitHub Actions or Azure DevOps) with identity-based auth and immutable artifacts.

### Core design rules

1. Build once, deploy many (same artifact per environment).
2. Use OpenID Connect (OIDC) federation for Azure auth.
3. Cache dependencies for deterministic and faster builds.
4. Block production deploy until smoke checks pass.

### GitHub Actions vs Azure DevOps

| Tool | Strong fit | Notes |
|---|---|---|
| GitHub Actions | Repo-native CI/CD, OIDC federation, marketplace actions | Fast setup, good for app teams |
| Azure DevOps | Enterprise approvals, release gates, centralized governance | Strong policy and approval chains |

| Decision factor | GitHub Actions | Azure DevOps |
|---|---|---|
| Identity model | OIDC federation with Entra app/workload identity | Service connections with approvals and governance controls |
| Pipeline-as-code location | Same repository as app/docs | YAML in repo or centralized templates |
| Approval and gates | Environment protection rules and required reviewers | Rich approvals, checks, and release gates |
| Best organizational fit | Product teams optimizing delivery speed | Central platform teams requiring controlled release process |
| Common risk if misused | Over-permissive workflow tokens across environments | Complex gate chains causing delayed emergency rollback |

!!! tip "Identity-based deployment"
    Prefer workload identity federation or managed identity over publish profiles and long-lived secrets. This reduces credential rotation burden and limits secret sprawl.

### Deployment validation and release safety

Validation must prove runtime readiness, not just deployment success.

### Required validation stages

1. **Health probe**: host is started and bindings initialized.
2. **Smoke tests**: call at least one HTTP path and one trigger path (queue/event) where applicable.
3. **Telemetry guard**: check exceptions, cold start spikes, and queue age after release.
4. **Gate decision**: swap/publish only if checks pass.

| Stage | Primary goal | Example checks | Tooling examples | Pass criteria |
|---|---|---|---|---|
| Health probe | Verify runtime startup readiness | Host status endpoint, binding initialization log | Health endpoint, Azure Monitor live metrics | Host ready and no startup exception burst |
| Smoke tests | Validate functional behavior on critical paths | HTTP invocation, queue/event processing path | Postman/Newman, integration test job, synthetic trigger message |
| Telemetry guard | Detect release-induced degradation | Exception rate, latency percentiles, queue age | Application Insights, Azure Monitor alerts, dashboards | Metrics within agreed release SLO thresholds |
| Gate decision | Control promotion to production | Manual/automated approval based on above checks | GitHub environment protection or Azure DevOps gate | All required checks green and approver sign-off recorded |

### Health endpoint pattern

- Expose a lightweight endpoint that verifies host readiness and critical dependency reachability.
- Do not include PII in health payloads.
- Keep timeout low to avoid masked dependency slowness.

??? note "Trigger-aware smoke testing"
    HTTP-only smoke tests are insufficient for event-driven apps. Include queue/event validation so listener startup, checkpointing, and retry behavior are exercised before cutover.

### Rollback patterns

Choose rollback path based on plan capabilities.

| Pattern | Best for | RTO profile |
|---|---|---|
| Slot swap-back | EP, Dedicated, Y1 with staging slot | Fastest |
| Artifact rollback | All plans including FC1 | Fast if prior artifact is retained |
| Config rollback | Any release with setting drift | Fast when config baseline is versioned |

### Recommended rollback order

1. Capture current state and compare it with the captured pre-release known-good state before any recovery write. Follow the [playbook's scoped recovery procedure](../troubleshooting/playbooks/deployment-failures.md#8-immediate-mitigations).
2. Consider slot swap-back only on a supported plan after verifying the previous release's contents and settings, including sticky settings, in the other slot. Otherwise, redeploy a retained, validated last-known-good artifact through the established deployment method.
3. If the diff proves release-induced configuration drift, restore only the affected keys or resource properties. Preserve unrelated values, prior key absence, and slot stickiness; never replay the whole snapshot. A missing trusted artifact is a reason to investigate or escalate, not to apply a configuration snapshot as a substitute.
4. After each approved action, validate host readiness, function discovery, trigger execution, and recovery metrics.

<!-- diagram-id: recommended-rollback-order -->
```mermaid
flowchart TD
    accTitle: Release validation and guarded rollback
    accDescr: Illustrative release flow. Failed validation or a detected regression leads to guarded recovery; no regression keeps the release. Recovery checks verified slot contents and settings, then a validated retained artifact, or investigation without speculative writes. After artifact redeployment, only proven configuration drift is restored before validation. Letter keys below retain the full step wording.
    A(["A: Stage artifact"]) --> B["B: Health and<br/>trigger smoke tests"]
    B --> C{"C: Validation<br/>passed?"}
    C -->|Yes| D["D: Swap or<br/>promote artifact"]
    D --> E["E: Telemetry<br/>guard window"]
    E --> F{"F: Regression<br/>detected?"}
    F -->|No| G(["G: Keep release;<br/>close deployment"])
    F -->|Yes| H["H: Rollback path"]
    C -->|No| H
    H --> I{"I: Supported slot;<br/>prior state verified?"}
    I -->|Yes| J["J: Approved<br/>swap-back"]
    I -->|No| R{"R: Validated artifact<br/>available?"}
    R -->|Yes| K["K: Redeploy<br/>known-good artifact"]
    R -->|No| N(["N: Investigate / escalate;<br/>no speculative writes"])
    K --> L{"L: Proven<br/>config drift?"}
    L -->|Yes| M["M: Scoped restore<br/>from prior state"]
    L -->|No| O(["O: Post-rollback<br/>validation"])
    J --> O
    M --> O
    %% Layout-only links tier branches; they add no recovery steps or arrows.
    G ~~~ H
    J ~~~ R
    N ~~~ K
    classDef neutral fill:#f2f4f8,stroke:#707e93,stroke-width:1.5px,color:#14202e;
    class A,B,C,D,E,F,G,H,I,J,R,K,N,L,M,O neutral;
```

**Reading key:** Diamonds ask questions; stadiums mark the start or an outcome.
This is an illustrative release workflow, subject to the scoped recovery procedure
above: failed preproduction validation alone does not authorize a production
swap-back or configuration write.

| Key | Full step or decision |
|---|---|
| A | Deploy artifact to staging slot or isolated preprod app |
| B | Run health and trigger-aware smoke tests |
| C | Validation passed |
| D | Swap to production or promote artifact |
| E | Monitor telemetry guard window |
| F | Regression detected |
| G | Keep release and close deployment |
| H | Execute rollback path |
| I | Supported slot with verified prior contents and settings? |
| J | Approved swap-back |
| R | Retained artifact validated and available? |
| K | Redeploy last-known-good artifact |
| N | Investigate or escalate without speculative writes |
| L | Scoped diff proves configuration drift? |
| M | Restore only proven keys or properties from captured prior state |
| O | Post-rollback validation |

<!-- diagram-id: recommended-rollback-order-2 -->
```mermaid
flowchart TD
    accTitle: Production incident rollback decisions
    accDescr: Illustrative incident flow: use an approved swap-back only with a supported slot and verified prior contents and settings; otherwise check the validated prior artifact or investigate without speculative writes. After redeployment, restore only proven configuration drift. Validate recovery metrics, close if stable, or escalate for diagnostics. Letter keys below retain the full step wording.
    A(["A: Production issue<br/>after deployment"]) --> B{"B: Supported slot;<br/>prior state verified?"}
    B -->|Yes| C["C: Approved<br/>swap-back"]
    B -->|No| D{"D: Validated artifact<br/>available?"}
    D -->|Yes| E["E: Redeploy<br/>prior artifact"]
    D -->|No| F(["F: Investigate / escalate;<br/>no speculative writes"])
    C --> G["G: Validate<br/>recovery metrics"]
    E --> K{"K: Proven<br/>config drift?"}
    K -->|Yes| L["L: Scoped restore<br/>from prior state"]
    K -->|No| G
    L --> G
    G --> H{"H: Service stable?"}
    H -->|Yes| I(["I: Close<br/>rollback action"])
    H -->|No| J(["J: Escalate incident;<br/>deep-dive diagnostics"])
    %% Layout-only links tier branches; they add no recovery steps or arrows.
    C ~~~ D
    F ~~~ E
    I ~~~ J
    classDef neutral fill:#f2f4f8,stroke:#707e93,stroke-width:1.5px,color:#14202e;
    class A,B,C,D,E,F,G,K,L,H,I,J neutral;
```

**Reading key:** Follow Yes/No answers, not the vertical alignment of outcomes.
Use the full conditions below and the scoped recovery procedure above before a write.

| Key | Full step or decision |
|---|---|
| A | Production issue after deployment |
| B | Supported slot with verified prior contents and settings? |
| C | Approved swap-back |
| D | Is prior artifact validated and available? |
| E | Redeploy prior artifact |
| F | Investigate or escalate without speculative writes |
| G | Validate recovery metrics |
| K | Scoped diff proves configuration drift? |
| L | Restore only proven keys or properties from captured prior state |
| H | Service stable? |
| I | Close rollback action |
| J | Escalate incident and deep-dive diagnostics |

## Common Mistakes / Anti-Patterns

| Mistake | Impact | Fix | Severity |
|---|---|---|---|
| Forcing the same package setting on every plan | Linux Y1 or Flex deployment failure | Enforce the plan/OS matrix; let remote build manage its output | High |
| Forgetting slot-sticky settings | Swap causes environment drift (wrong endpoints/secrets) | Mark environment-specific settings as slot-sticky and validate before swap | High |
| Skipping staging validation before swap | Production incidents immediately after cutover | Require health + smoke + telemetry gates for slot promotion | High |
| Publishing to FC1 with wrong deployment assumptions | Failed release due to Kudu/SCM dependency or unsupported storage/deploy path | Use FC1-supported deployment methods (`func publish` or One Deploy) and validate deployment storage configuration early | Medium-High |

## Validation Checklist

### Pre-deploy

- Confirm plan-specific deployment method compatibility.
- Confirm artifact built once and signed/versioned.
- Confirm `WEBSITE_RUN_FROM_PACKAGE` strategy for supported plans.
- Confirm slot-sticky settings list is current.
- Confirm rollback artifact/config snapshot exists.

### During deploy

- Deploy to staging slot (or isolated pre-production app on FC1).
- Run health and trigger-aware smoke tests.
- Review telemetry deltas (exceptions, queue age, latency percentiles).
- Approve cutover only after gates pass.

### Post-deploy

- Re-check trigger lag/backlog and failure rate.
- Verify budget and scale guardrails remain intact.
- Capture release metadata for incident correlation.

| Stage | Check | Tool or command | Pass criteria |
|---|---|---|---|
| Pre-deploy | Plan-specific deployment method compatibility confirmed | Architecture checklist and pipeline config review | Method matches hosting plan capabilities |
| Pre-deploy | Artifact built once and versioned/signed | CI artifact metadata and provenance record | Single immutable artifact selected for release |
| Pre-deploy | Package strategy confirmed | Shared read-only deployment precheck | `1` only for supported local-package workflows; actual URL for Linux Y1; no setting on Flex or manually forced setting for remote build |
| Pre-deploy | Slot-sticky settings list validated | `az functionapp config appsettings list --resource-group "<resource-group>" --name "<app-name>" --slot "staging" --query "[].{name:name, slotSetting:slotSetting}" --output table` | Environment-specific settings marked sticky; projection excludes values so connection strings and keys never appear in shareable output |
| Pre-deploy | Rollback artifact/config snapshot exists | Release manifest and config snapshot store | Last-known-good artifact and config retrievable |
| During deploy | Deploy to staging slot or isolated FC1 preprod app | Pipeline deploy job | Deployment succeeded without runtime startup errors |
| During deploy | Health and trigger-aware smoke tests passed | Automated smoke test suite and synthetic trigger checks | Critical user and trigger paths pass |
| During deploy | Telemetry delta reviewed | Application Insights dashboard and alerts | Exception/latency/queue-age within threshold |
| During deploy | Cutover approval recorded | Protected environment gate or release approval | Required approvers and checks completed |
| Post-deploy | Trigger lag/backlog and failure rate rechecked | Queue metrics and Function monitoring workbook | No sustained backlog growth or failure spike |
| Post-deploy | Budget and scale guardrails verified | Cost dashboard and autoscale policy review | No unexpected cost/scale regression |
| Post-deploy | Release metadata captured for correlation | Change record and deployment annotations | Incident triage can map telemetry to release |

<!-- diagram-id: post-deploy -->
```mermaid
flowchart TD
    accTitle: Plan-specific deployment and validation
    accDescr: Illustrative package deployment choices for Windows Consumption, Linux Consumption, Flex Consumption, Premium and Dedicated. Four plan branches converge on health and smoke validation. Yes leads to swap or artifact promotion and a telemetry gate; No leads to the scoped recovery procedure, not an unconditional configuration restore. Letter keys below retain the full step wording.
    A(["A: Commit and build"]) --> B{"B: Hosting plan"}
    B -->|Windows Y1| C["C: ZIP to staging;<br/>run-from-package"]
    B -->|Linux Y1| L["L: Remote build /<br/>package URL"]
    L --> F
    B -->|FC1| D["D: func publish<br/>or One Deploy"]
    B -->|EP or Dedicated| E["E: ZIP to staging;<br/>warm and test"]
    C --> F["F: Health and<br/>smoke validation"]
    D --> F
    E --> F
    F --> G{"G: Validation<br/>passed?"}
    G -->|Yes| H["H: Swap or<br/>promote artifact"]
    G -->|No| I(["I: Artifact / config<br/>recovery; see procedure"])
    H --> J(["J: Post-deploy<br/>telemetry gate"])
    %% Layout-only links tier plan branches; they add no deployment steps or arrows.
    C ~~~ L
    L ~~~ D
    D ~~~ E
    I ~~~ H
    classDef neutral fill:#f2f4f8,stroke:#707e93,stroke-width:1.5px,color:#14202e;
    class A,B,C,L,D,E,F,G,H,I,J neutral;
```

**Reading key:** The four plan branches are alternatives, not sequential deploys.
Windows Y1 and EP use the slot path shown here; Dedicated requires a [slot-capable App Service tier (Standard, Premium or Isolated)](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots), otherwise validate in an isolated app. Linux Y1 uses an isolated app, and FC1 has no slots.
“Promote artifact” is a pipeline
decision, not a Flex slot swap. Recovery at I follows the guarded procedure above;
configuration restoration requires proven drift, and Flex recovery uses another
deployment rather than an automatic platform undo.

| Key | Full step or decision |
|---|---|
| A | Commit and Build |
| B | Hosting plan |
| C | ZIP deploy to staging slot + run-from-package |
| L | Remote build or external package URL in isolated app |
| D | func publish or One Deploy |
| E | ZIP deploy to staging slot + warm + test |
| F | Health and smoke validation |
| G | Validation passed |
| H | Swap or promote artifact |
| I | Rollback artifact or config — subject to the scoped recovery procedure above |
| J | Post-deploy telemetry gate |

## See Also

- [Operations: Deployment](../operations/deployment.md)
- [Platform: Hosting](../platform/hosting.md)
- [Platform: Scaling](../platform/scaling.md)
- [Troubleshooting Playbooks](../troubleshooting/playbooks/index.md)
- [Linux Consumption deployment tutorial](../language-guides/python/tutorial/consumption/02-first-deploy.md)
- [Flex deployment tutorial](../language-guides/python/tutorial/flex-consumption/02-first-deploy.md)
- [Premium deployment tutorial](../language-guides/python/tutorial/premium/02-first-deploy.md)
- [Dedicated deployment tutorial](../language-guides/python/tutorial/dedicated/02-first-deploy.md)

## Sources

- [Deployment technologies in Azure Functions (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies)
- [Package-based deployment for Azure Functions (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push)
- [Flex Consumption deployment and availability caveats](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)
- [Flex site update strategies and limitations](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates)
- [Recover from a bad Flex deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments)
- [Deployment slot swap behavior](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots)
- [App Service staging-slot tier requirements](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)

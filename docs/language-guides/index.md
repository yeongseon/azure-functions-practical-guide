---
content_sources:

  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell
  diagrams:
    - id: language-guides
      type: flowchart
      source: self-generated
      justification: Flow view of language guides, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell
---
# Language Guides

The Language Guides section maps Azure Functions platform concepts to language-specific implementation models for **Python**, **Node.js**, **.NET**, **Java**, and **PowerShell**.

Use this section after reading platform fundamentals so you can apply the same architecture and operations decisions in the language stack your team ships.

<!-- diagram-id: language-guides -->
```mermaid
flowchart TD
    accTitle: Language guide navigation map
    accDescr: This guide's language sections are Python, Node.js, .NET, Java and PowerShell. Each arrow leads from the Language Guides index to a language section; the vertical arrangement does not prescribe a learning order between languages.
    LG[Language Guides] --> P[Python]
    LG --> N[Node.js]
    LG --> D[.NET]
    LG --> J[Java]
    LG --> PS[PowerShell]
    %% Layout-only links tier the destinations; they add no reading steps or semantic arrows.
    P ~~~ N
    N ~~~ D
    D ~~~ J
    J ~~~ PS
```

!!! tip "Platform-first, then language"
    Start with [Platform](../platform/index.md) for architecture, hosting, scaling, networking, and security decisions.
    Then use the language guides to implement those decisions with the correct worker and programming model.

## Supported language tracks

| Language | Guide | Current status | Best starting point |
|----------|-------|----------------|---------------------|
| Python | [Python guide](python/index.md) | **Most complete (reference implementation)** | [Tutorial plan chooser](python/tutorial/index.md) |
| Node.js | [Node.js guide](nodejs/index.md) | Roadmap + starter content | [Node.js quick start](nodejs/index.md#quick-start-http-trigger-nodejs-v4-model) |
| .NET | [.NET guide](dotnet/index.md) | Roadmap + starter content | [.NET isolated quick start](dotnet/index.md#quick-start-http-trigger-net-isolated) |
| Java | [Java guide](java/index.md) | Roadmap + starter content | [Java quick start](java/index.md#quick-start-http-trigger-java) |
| PowerShell | [PowerShell guide](powershell/index.md) | Full track (4 hosting plans) | [Tutorial plan chooser](powershell/tutorial/index.md) |

These statuses describe written tutorial coverage, not Azure execution evidence. Per the [Validation Evidence Audit](../reference/validation-evidence-audit.md), Python, Node.js, .NET, and Java tutorials carry documented/reported `az_cli` records (not live-verified), while PowerShell tutorials currently have no reported `az_cli` or Bicep records (all not tested).

## Worker and programming model comparison

This table aligns with Microsoft Learn references for each language runtime.

| Language | Worker model | Primary programming model | Runtime versions (Functions 4.x) | Learn reference |
|----------|--------------|---------------------------|-----------------------------------|-----------------|
| Python | Out-of-process language worker (gRPC) | v2 decorator-based model (`func.FunctionApp`) | Python 3.10, 3.11, 3.12 (plus preview tracks documented in Learn) | Python developer guide |
| Node.js | Out-of-process language worker (gRPC) | v4 code-first model (`app.http()`, `app.timer()`, `app.storageQueue()`) | Node.js 18, 20, 22 | Node.js developer guide |
| .NET | In-process **or** isolated worker (recommended: isolated) | Attribute-based triggers and bindings | .NET 8 (LTS) for isolated worker in this guide baseline | .NET class library guide |
| Java | Out-of-process language worker (JVM) | Annotation-based model (`@FunctionName`, trigger/binding annotations) | Java 8, 11, 17, 21 | Java developer guide |
| PowerShell | Out-of-process language worker (PowerShell host) | Classic `function.json` model (`param` + `Push-OutputBinding`) | PowerShell 7.4 (7.6 preview) | PowerShell developer reference |

## How to use this section

1. Confirm plan and architecture in [Platform](../platform/index.md).
2. Open your language index and validate worker/runtime assumptions.
3. Follow quick-start + reference links for local run and deployment.
4. Use operations guidance for deployment, monitoring, and recovery.

## Language guide map

### Python (reference implementation)

- [Python guide index](python/index.md)
- [Tutorial](python/tutorial/index.md) — 4 hosting plan tracks × 7 tutorials each.
- [Recipes](python/recipes/index.md) — practical integration patterns.
- [v2 Programming Model](python/v2-programming-model.md)
- [Python Runtime](python/python-runtime.md)
- [CLI Cheatsheet](python/cli-cheatsheet.md)
- [host.json Reference](python/host-json.md)
- [Environment Variables](python/environment-variables.md)
- [Platform Limits](python/platform-limits.md)
- [Troubleshooting](python/troubleshooting.md)

### Node.js

- [Node.js guide index](nodejs/index.md)
- Includes v4 model overview, differences from Python, and quick start.
- Uses official Learn reference as the source of truth for feature support.

### .NET

- [.NET guide index](dotnet/index.md)
- Focuses on isolated worker as default for new projects.
- Includes migration-oriented framing for teams with in-process apps.

### Java

- [Java guide index](java/index.md)
- Covers annotation-based function model and runtime targeting.
- Includes baseline HTTP trigger example and roadmap.

### PowerShell

- [PowerShell guide index](powershell/index.md)
- [Tutorial](powershell/tutorial/index.md) — 4 hosting plan tracks × 7 tutorials each.
- [Recipes](powershell/recipes/index.md) — practical integration patterns.
- [PowerShell Programming Model](powershell/powershell-programming-model.md)
- [PowerShell Runtime](powershell/powershell-runtime.md)
- [CLI Cheatsheet](powershell/cli-cheatsheet.md)
- [host.json Reference](powershell/host-json.md)
- [Environment Variables](powershell/environment-variables.md)
- [Platform Limits](powershell/platform-limits.md)
- [Troubleshooting](powershell/troubleshooting.md)

## Design boundaries

- **Platform docs** explain *why* to choose plan/network/reliability patterns.
- **Language docs** explain *how* to implement those patterns in code.
- **Operations docs** explain *how to run* workloads safely in production.

## See Also

- [Platform](../platform/index.md)
- [Operations](../operations/index.md)
- [Troubleshooting](../troubleshooting/index.md)
- [Start Here](../start-here/index.md)

## Sources

- [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python)
- [Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node)
- [.NET class library guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library)
- [Java developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java)
- [PowerShell developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell)

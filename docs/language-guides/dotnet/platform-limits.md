---
content_sources:

  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies
  diagrams:
    - id: platform-limits
      type: flowchart
      source: self-generated
      justification: Flow view of platform limits, synthesized from Microsoft Learn documentation cited on this page.
      based_on:
        - https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json
        - https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
        - https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan
---
# Platform Limits

Plan-specific limits relevant to .NET isolated worker apps.

<!-- diagram-id: platform-limits -->
```mermaid
flowchart TD
    accTitle: Platform limits reading flow
    accDescr: The illustrated workflow proceeds from Configuration to Build, Deploy and Observe.
    A[Configuration] --> B[Build]
    B --> C[Deploy]
    C --> D[Observe]
```

## Topic/Command Groups

| Limit | Consumption | Flex Consumption | Premium | Dedicated |
|-------|-------------|------------------|---------|-----------|
| Default timeout | 5 min | 30 min | 30 min | 30 min |
| Max timeout | 10 min | Unlimited | Unlimited | Unlimited |
| Scale out | Up to 200 (Windows), up to 100 (Linux) | Up to 1000 | Up to 100 | Tier based |
| VNet integration | No | Yes | Yes | Yes |
| Kudu/SCM site | Not available on Linux Consumption | Not available | Available | Available |
| Custom containers (complete Function App image) | Not supported | Not supported (GA) | Supported | Supported |
| Container image for OS-level dependencies (worker-only, .NET isolated 10/11) | Not supported | Preview | Not applicable | Not applicable |
| Deployment slots | No | No | Yes | Yes |

## Usage Notes

- Flex Consumption does not support Kudu/SCM endpoints.
- Flex Consumption does not support a complete custom Function App container image (the Premium/Dedicated model). In preview, Flex Consumption supports a worker-only Linux `amd64` container image for OS-level dependencies for .NET isolated on .NET 10 or .NET 11, Python 3.13-3.15, Node.js 24, and Go 1.27; it does not replace the GA complete-image model and does not extend to PowerShell or Java. See [deployment model comparison](../../platform/hosting.md#deployment-model-code-package-ga-vs-worker-only-container-preview) and [Use OS-level dependencies via containers with Azure Functions Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies).
- Flex Consumption routes all traffic through the integrated VNet.
- Linux Consumption does not provide Kudu/SCM endpoints.

### HTTP considerations
- Azure Load Balancer idle timeout is 230 seconds for HTTP clients.
- Use async status patterns for long-running work.
- Prefer Durable orchestration for workflows beyond request/response windows.

## See Also
- [.NET Language Guide](index.md)
- [.NET Runtime](dotnet-runtime.md)
- [.NET Isolated Worker Model](isolated-worker-model.md)
- [Recipes Index](recipes/index.md)

## Sources
- [Azure Functions .NET isolated worker guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide)
- [Azure Functions host.json reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json)
- [Azure Functions hosting options and scale comparison](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
- [Azure Functions Consumption plan details](https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan)
- [Use OS-level dependencies via containers with Azure Functions Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-os-level-dependencies)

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
# Troubleshooting

Quick reference for Java Azure Functions operational workflows.

## Topic/Command Groups

<!-- diagram-id: topic-command-groups -->
```mermaid
flowchart TD
    accTitle: Java guide troubleshooting reading flow
    accDescr: The illustrated investigation proceeds from Symptom to Hypothesis, Evidence, Fix and Validation; these are reading stages, not exhaustive diagnostic branches or proof that a proposed fix succeeds.
    A[Symptom] --> B[Hypothesis]
    B --> C[Evidence]
    C --> D[Fix]
    D --> E[Validation]
```

### Quick checks

1. Verify app settings with `az functionapp config appsettings list --name $APP_NAME --resource-group $RG --query "[].{name:name, slotSetting:slotSetting}" --output table` (the projection returns only setting names and slot-setting flags, never values, for safe shareable diagnostics).
2. Confirm runtime with `az functionapp config show --name $APP_NAME --resource-group $RG --query linuxFxVersion --output tsv`.
3. Stream logs with `az functionapp log tail --name $APP_NAME --resource-group $RG`.
4. Rebuild and redeploy using `mvn clean package` and `mvn azure-functions:deploy`.

### Typical Java issues

- Missing `FUNCTIONS_WORKER_RUNTIME=java`.
- Incompatible JDK level between local build and cloud runtime.
- Missing `azure-functions-java-library` dependency.
- Overly small heap settings causing OOM under load.

## Review Matrix

| Review area | Page-specific check |
|---|---|
| Scope | Confirm the guidance applies to Troubleshooting. |
| Source basis | Validate the recommendation against the Microsoft Learn sources in this page. |
| Evidence | Capture command output, portal state, metrics, logs, or screenshots before treating the result as proven. |

## See Also

- [Java Runtime](java-runtime.md)
- [Annotation Programming Model](annotation-programming-model.md)
- [Operations Overview](../../operations/index.md)

## Sources

- [Azure Functions Java developer guide (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java)
- [Azure Functions CLI reference (Microsoft Learn)](https://learn.microsoft.com/en-us/cli/azure/functionapp)

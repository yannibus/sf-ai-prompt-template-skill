---
name: sf-ai-prompt-template
description: >
  Expert in creating, updating, debugging, and deploying
  Salesforce GenAiPromptTemplate metadata (Prompt Builder, API v66).
  TRIGGER when: user creates or edits .genAiPromptTemplate-meta.xml files,
  asks about Prompt Builder templates, data providers (Apex/Flow/RAG/Einstein Search),
  merge fields {!$Input:...}, template versioning, LLM model selection,
  invocation from Apex/LWC/Flow/Agentforce, or deployment of GenAiPromptTemplate metadata.
  DO NOT TRIGGER when: full agent configuration (use sf-ai-agentforce),
  agent testing (use sf-ai-agentforce-testing), pure Apex without templates (use sf-apex),
  pure Flow without templates (use sf-flow), deployment orchestration only (use sf-deploy).
license: MIT
compatibility: "Requires API v66.0+ (Spring '26)"
metadata:
  version: "1.0.0"
  author: "Yann Jourdain"
---

# sf-ai-prompt-template: Salesforce GenAiPromptTemplate Expert

**Dedicated and exhaustive skill** for everything related to Salesforce Prompt Templates (`GenAiPromptTemplate`).
Covers the full lifecycle: design → XML authoring → data providers → versioning → invocation → deployment → debugging.

> For full Agentforce agent configuration (topics, plugins, actions) → [sf-ai-agentforce](../sf-ai-agentforce/SKILL.md)
> For deployment only → [sf-deploy](../sf-deploy/SKILL.md)

---

## Skill Scope

| Need | Covered here |
|------|-------------|
| Create a template from scratch | ✅ Guided phase-by-phase workflow |
| Update a Published template | ✅ Immutability versioning rules |
| Apex Invocable data provider | ✅ Annotation, Request/Response, XML |
| Flow data provider (Template-Triggered) | ✅ Syntax, constraints, merge fields |
| Einstein Search / RAG data provider | ✅ Dynamic Retriever, parameters, grounding |
| Related List data provider | ✅ getRelatedList, parameters |
| Template chaining | ✅ Intermediate Flow pattern |
| Invocation from Apex | ✅ Full ConnectApi with additionalConfig |
| Invocation from LWC | ✅ LWC → Apex pattern (mandatory) |
| Invocation from Flow | ✅ "Prompt Template" Action in Flow |
| Invocation from Agentforce | ✅ GenAiFunction + GenAiPlugin |
| Direct REST invocation | ✅ Endpoint + JSON payload |
| Structured Outputs (JSON) | ✅ Lightning Type, limits |
| LLM model selection | ✅ Complete table 30+ models API 66 |
| Known deployment errors | ✅ 8 errors + fixes |
| Tests (Preview, Mock, SeeAllData) | ✅ 5 approaches |
| Agentforce activation | ✅ GenAiFunction XML |

---

## Creation Workflow — Phase by Phase

### PHASE 0 — Context Gathering

Before generating anything, collect:

1. **Name**: Readable MasterLabel → derived DeveloperName (spaces → `_`, max 40 chars, no `-`)
2. **Type**: See [references/types-and-visibility.md](references/types-and-visibility.md)
3. **Visibility**: `Global` (standard), `API` (programmatic only), `Locked` (ISV)
4. **LLM Model**: See [references/llm-models.md](references/llm-models.md)
5. **Inputs**: For each input → apiName, type (`SOBJECT://X` or `primitive://String`), required?
6. **Data Providers**: Apex? Flow? Einstein Search/RAG? Related List? None?
7. **Prompt content**: Draft with `{!$Input:...}` expressions identified
8. **isOverridable**: `false` by default (IRREVERSIBLE if `true`)
9. **outputLanguageMode**: Multilingual? `UserLanguage` or `OrgLanguage`
10. **RelatedEntity / RelatedField**: Required depending on type (see types)

### PHASE 1 — Pre-generation Validation (blocking)

- [ ] DeveloperName ≤ 40 chars, no `-`, no special characters
- [ ] Valid type in API 66 (not `einstein_gpt__caseSummary` — deprecated)
- [ ] `relatedEntity` present if type is `fieldCompletion`, `recordSummary`, `salesEmail`, `caseEmailDraft`
- [ ] `relatedField` present if type is `fieldCompletion`
- [ ] Each `referenceName` = `Input:ApiName` exactly
- [ ] Each `{!$...}` references a declared input or data provider
- [ ] If `isOverridable: true` → explicit confirmation required
- [ ] LLM model activated in target org (check Einstein Setup)
- [ ] ≤ 5 inputs per Flex template (platform limit)

If any check fails → STOP and fix.

### PHASE 2 — XML Generation

See complete structure: [references/xml-structure.md](references/xml-structure.md)

### PHASE 3 — Data Providers

See exhaustive guide: [references/data-providers.md](references/data-providers.md)

### PHASE 4 — Deployment

See checklist: [references/deployment.md](references/deployment.md)

---

## Critical Rules — Never Forget

### Versioning — IMMUTABILITY
- A `Published` version is **permanently immutable**. Never modify its content.
- To update: create a **new version** in the XML, place it FIRST.
- The **first** version in the XML file becomes the active version.
- Keep all previous versions AT THE BOTTOM (required history for Metadata API update).
- **Never** copy a `versionIdentifier` (base64 hash) between orgs — it is org-specific.
- For a first deployment: do not include `versionIdentifier` (SF generates it).

### Metadata API Update — CRITICAL RULE
When updating via Metadata API or `sf project deploy`:
→ Send the **COMPLETE** structure with ALL versions (new + existing)
→ Sending only the new version = silent deletion of history

### Deployment — Mandatory Order
1. Custom Objects / Fields (`relatedEntity`, `relatedField`)
2. Apex classes (data providers)
3. Flows (data providers)
4. **GenAiPromptTemplate**
5. Flows that *invoke* the template
6. GenAiFunction / GenAiPlugin / agent

### Change Sets — FORBIDDEN for
- Templates with Einstein Search Retrievers (RAG)
- Flex templates with existing Published versions in the target org
→ Use SF CLI only

---

## Invocation — Quick Reference

| From | Method | Detail |
|------|--------|--------|
| Apex | `ConnectApi.EinsteinLLM.generateMessagesForPromptTemplate()` | Key inputParams = `"Input:" + apiName` |
| LWC | Via Apex only | LWC cannot call ConnectApi directly |
| Flow | "Prompt Template" Action | Output = `generatedText` variable |
| Agentforce | GenAiFunction → GenAiPlugin | Visibility `Global` or `API` required |
| REST | `POST /einstein/prompt-template/{devName}/generations` | Bearer token |

Full guides: [references/invocation.md](references/invocation.md)

---

## Merge Fields — Quick Reference

| Expression | Source |
|-----------|--------|
| `{!$Input:InputName.Field}` | Field from an SObject input |
| `{!$Input:InputName}` | Full input (for passing to a provider) |
| `{!$Input:StringInput}` | Value of a String input |
| `{!$Flow:FlowApiName.Prompt}` | Output from a Flow provider |
| `{!$Apex:ClassName.Prompt}` | Output from an Apex provider |
| `{!$EinsteinSearch:RetrieverName.results}` | RAG results |
| `{!$RelatedList:Object.RelatedList.Records}` | Related list records |
| `{!$User.Name}` | Current user |
| `{!$User.Email}` | User email |
| `{!$Organization.Name}` | Org name |

---

## Common Errors — Quick Diagnosis

| Error | Cause | Fix |
|-------|-------|-----|
| `Property 'outputLanguageMode' not valid in version 65.0` | `sfdx-project.json` or `package.xml` on v65 | Upgrade both to `66.0` |
| `Prompt Template Type is not valid` | Deprecated type (`caseSummary`) or invalid type | Use a valid v66 type |
| `Element {overridable} invalid at this location` | Changeset to newer org | Use SF CLI |
| `Required field is missing: entryDialog` | Outdated CLI plugin | `sf plugins install @salesforce/plugin-deploy-retrieve` |
| `'DYW2v9Uc...=_1' is not a valid value for xsd:int` | versionIdentifier hash copied between orgs | Deploy as `Draft`, activate manually |
| `INSUFFICIENT_ACCESS on GenAiPromptTemplate` | Missing `Prompt Template Manager` permission | Assign the permission set |
| `We can't find an action with the name...` | Flow references an undeployed template | Deploy the template FIRST |
| `Failure to create template: We couldn't validate` | LLM model not activated in target org | Check Einstein Setup + model activated |

Full error guide: [references/deployment.md](references/deployment.md)

---

## Cross-Skill Integrations

| Need | Skill |
|------|-------|
| Write the Apex data provider class | [sf-apex](../sf-apex/SKILL.md) |
| Create the Flow data provider (Template-Triggered) | [sf-flow](../sf-flow/SKILL.md) |
| Configure the full agent (topics, plugins) | [sf-ai-agentforce](../sf-ai-agentforce/SKILL.md) |
| Deploy / validate | [sf-deploy](../sf-deploy/SKILL.md) |
| Test the agent | [sf-ai-agentforce-testing](../sf-ai-agentforce-testing/SKILL.md) |
| User permissions | [sf-permissions](../sf-permissions/SKILL.md) |

---

## Reference Map

| File | Content |
|------|---------|
| [references/xml-structure.md](references/xml-structure.md) | Complete XML structure + annotated examples |
| [references/types-and-visibility.md](references/types-and-visibility.md) | 5 template types + visibility modes |
| [references/data-providers.md](references/data-providers.md) | Apex, Flow, RAG, Related List — full XML + code |
| [references/llm-models.md](references/llm-models.md) | 30+ models API 66 (Bedrock, OpenAI, Gemini) |
| [references/invocation.md](references/invocation.md) | Apex, LWC, Flow, REST, Agentforce — full code |
| [references/deployment.md](references/deployment.md) | package.xml, CLI, scratch org, errors, tests |

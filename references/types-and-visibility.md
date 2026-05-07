<!-- Parent: sf-ai-prompt-template/SKILL.md -->
# Template Types and Visibility — API v66

## The 5 Valid Types in API 66

### `einstein_gpt__flex` ← RECOMMENDED TYPE

| Attribute | Value |
|-----------|-------|
| Use | Versatile templates — agents, LWC, Apex, Flow, REST |
| `relatedEntity` | Optional (up to 5 objects) |
| `relatedField` | N/A |
| Inputs | `primitive://String` or `SOBJECT://ObjectName` |
| Invocation | Via `ConnectApi.EinsteinLLM`, Flow Action, REST API, agent action |
| Specifics | `KnowledgeArticleVersion` supported only in this type |
| Limitation | **Maximum 5 inputs** per version |

**When to choose Flex:**
- Non-standard use cases (don't fit other types)
- Programmatic invocation from Apex, LWC, or REST
- Usage in an Agentforce agent
- Templates with complex data providers (RAG, Apex, chaining)

---

### `einstein_gpt__fieldCompletion`

| Attribute | Value |
|-----------|-------|
| Use | Auto-completion of a field on a Lightning record (Einstein ✨ button) |
| `relatedEntity` | **Required** — object carrying the field |
| `relatedField` | **Required** — e.g. `Case.Quick_Summary__c` |
| Inputs | One `SOBJECT://ObjectName` input required |
| UI Activation | Einstein sparkle icon on the configured field |

**Constraints:**
- Cannot populate Rich Text Area fields
- Requires **Dynamic Forms** enabled on the Lightning Page
- The object must have an accessible Name field
- Not programmatically invocable (UI only)

---

### `einstein_gpt__recordSummary`

| Attribute | Value |
|-----------|-------|
| Use | Record summary displayed in the Einstein/Copilot sidebar |
| `relatedEntity` | **Required** |
| `relatedField` | N/A |
| Inputs | One `SOBJECT://ObjectName` input required |
| Display | Read-only Einstein panel |

---

### `einstein_gpt__salesEmail`

| Attribute | Value |
|-----------|-------|
| Use | Sales email generation from the Email Composer |
| `relatedEntity` | **Required** — limited to `Lead`, `Contact`, `PersonAccount` |
| `relatedField` | N/A |
| Inputs | Typical `Sender` and `Recipient` |
| Required permission | `Einstein Sales Emails` permission set |
| Typical merge fields | `{!$Input:Sender.Name}`, `{!$Input:Recipient.FirstName}` |

---

### `einstein_gpt__caseEmailDraft`

| Attribute | Value |
|-----------|-------|
| Use | Email reply drafting for Service Cloud agents |
| `relatedEntity` | **Required** — `Case` only |
| `relatedField` | N/A |
| Inputs | `SOBJECT://Case` input required |
| Integration | Service Cloud Console, Email tab |

---

### ~~`einstein_gpt__caseSummary`~~ — DEPRECATED

**Do not use.** Replaced by `einstein_gpt__recordSummary` with `relatedEntity: Case`.
Using this type causes the error: `Prompt Template Type is not valid`.

---

## Comparison Table

| Type | relatedEntity | relatedField | Invocable via code | UI |
|------|:---:|:---:|:---:|:---:|
| `einstein_gpt__flex` | Optional | ❌ | ✅ | Setup |
| `einstein_gpt__fieldCompletion` | ✅ Required | ✅ Required | ❌ | Dynamic Forms |
| `einstein_gpt__recordSummary` | ✅ Required | ❌ | ❌ | Einstein Sidebar |
| `einstein_gpt__salesEmail` | ✅ Required (Lead/Contact) | ❌ | ❌ | Email Composer |
| `einstein_gpt__caseEmailDraft` | ✅ Required (Case) | ❌ | ❌ | Service Console |

---

## Visibility Modes

| Value | Accessible from | Editable | Use |
|-------|----------------|---------|-----|
| `Global` | Prompt Builder UI + API + Flow + Agents | ✅ Yes | Standard — client production |
| `API` | API / Apex / Flow only (not in PB UI) | ✅ Yes | Templates invoked programmatically only |
| `Locked` | Prompt Builder UI + API (visible but non-editable) | ❌ No | ISV — proprietary templates to protect |
| `Internal` | Salesforce internal Java only | — | Salesforce internal use — do not create |

**Visibility rule for Flex templates:**
- `Global`: standard for client templates
- `API`: when the template should never appear in Prompt Builder (Apex-only invocation)
- `Locked`: only for ISVs distributing managed packages

---

## `outputLanguageMode` (new API 66 — Spring '26)

Position in the XML: root-level field.

| Value | Behavior |
|-------|---------|
| `UserLanguage` | The LLM generates the response in the language of the logged-in user (SF user locale) |
| `OrgLanguage` | The LLM generates the response in the organization's default language |
| *(absent)* | Default behavior (typically the prompt's language) |

**Use case:**
Multilingual org (FR, ES, EN agents) → `UserLanguage`: each agent receives the response in their own language even if the prompt is in English.

```xml
<outputLanguageMode>UserLanguage</outputLanguageMode>
```

---

## `isOverridable`

```xml
<isOverridable>false</isOverridable>  <!-- recommended default -->
<isOverridable>true</isOverridable>   <!-- ISV only — IRREVERSIBLE -->
```

- `false` (default): the template cannot be replaced by the admin of the destination org
- `true`: the admin can customize the template in their org
- **IRREVERSIBLE**: once deployed in a managed package with `false`, this constraint cannot be lifted without a new major version of the package

---

## Decision Tree — Which Type to Choose?

```
Need to complete a field in the UI?
  └─→ YES → einstein_gpt__fieldCompletion
      (Dynamic Forms required, relatedField required)

Need a summary in the Einstein sidebar?
  └─→ YES → einstein_gpt__recordSummary (relatedEntity required)

Need to generate a sales email from the Email Composer?
  └─→ YES → einstein_gpt__salesEmail (Lead/Contact/PersonAccount only)

Need to draft a reply email from the Service Console?
  └─→ YES → einstein_gpt__caseEmailDraft (Case only)

All other cases (agents, LWC, Apex, automation, RAG...):
  └─→ einstein_gpt__flex ← DEFAULT CHOICE
```

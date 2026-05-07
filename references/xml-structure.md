<!-- Parent: sf-ai-prompt-template/SKILL.md -->
# XML Structure — GenAiPromptTemplate

## Root-Level Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `masterLabel` | String | Yes | Label displayed in Prompt Builder UI |
| `developerName` | String | Yes | API name — max 40 chars, no `-`, no `__c` |
| `description` | String | No | Free description of the use case |
| `type` | Enum | Yes | See [types-and-visibility.md](types-and-visibility.md) |
| `visibility` | Enum | Yes | `Global` / `API` / `Locked` / `Internal` |
| `relatedEntity` | String | Conditional | Object API name (e.g. `Case`). Required for `fieldCompletion`, `recordSummary`, `salesEmail`, `caseEmailDraft` |
| `relatedField` | String | Conditional | Target field API name (e.g. `Case.Quick_Summary__c`). Required only for `fieldCompletion` |
| `isOverridable` | Boolean | No | `false` by default. IRREVERSIBLE if `true` (ISV use) |
| `outputLanguageMode` | Enum | No | `UserLanguage` or `OrgLanguage` — new in API 66 |
| `activeVersionIdentifier` | String | No (managed by SF) | Base64 hash + `_N` — DO NOT copy between orgs |
| `createdInVersion` | String | No (managed by SF) | API version at creation |
| `templateVersions` | Object[] | Yes | Prompt versions (one or more) |

## `templateVersions` Sub-Object

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `content` | String | Yes | Prompt text with `{!$...}` merge fields |
| `primaryModel` | String | Yes | LLM API name — see [llm-models.md](llm-models.md) |
| `status` | Enum | Yes | `Published` (immutable) or `Draft` (editable) |
| `versionIdentifier` | String | No (managed by SF) | Base64 hash + `_N` — DO NOT copy between orgs |
| `inputs` | Object[] | Conditional | One entry per input variable |
| `templateDataProviders` | Object[] | No | One block per external data provider |

## `inputs` Sub-Object

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `apiName` | String | Yes | Variable name (e.g. `Case`, `Description`) |
| `definition` | String | Yes | `SOBJECT://ObjectApiName` or `primitive://String` or `primitive://ID` |
| `masterLabel` | String | No | Display label |
| `referenceName` | String | Yes | **Mandatory format**: `Input:ApiName` |
| `required` | Boolean | Yes | `true` or `false` |

## `templateDataProviders` Sub-Object

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `definition` | String | Yes | Provider URI — see [data-providers.md](data-providers.md) |
| `referenceName` | String | Yes | Identifier used in merge fields |
| `parameters` | Object[] | No | Input parameter mapping for the provider |

## `parameters` Sub-Object (inside templateDataProviders)

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `parameterName` | String | Yes | Name of the parameter expected by the provider |
| `definition` | String | Yes | Parameter type (`primitive://String`, `SOBJECT://Case`, `primitive://List<String>`) |
| `isRequired` | Boolean | Yes | `true` or `false` |
| `valueExpression` | String | Yes | Static value or merge field (e.g. `{!$Input:Case.Id}`) |

---

## Example 1 — Simple Flex (String inputs)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<GenAiPromptTemplate xmlns="http://soap.sforce.com/2006/04/metadata">
    <description>Analyzes a Salesforce flow from its metadata</description>
    <masterLabel>Describe Flow</masterLabel>
    <type>einstein_gpt__flex</type>
    <visibility>Global</visibility>
    <isOverridable>false</isOverridable>

    <templateVersions>
        <content>As a Salesforce expert, analyze this flow:
{!$Input:FlowMetadata}

Additional instructions: {!$Input:Description}</content>

        <inputs>
            <apiName>FlowMetadata</apiName>
            <definition>primitive://String</definition>
            <masterLabel>Flow Metadata</masterLabel>
            <referenceName>Input:FlowMetadata</referenceName>
            <required>true</required>
        </inputs>
        <inputs>
            <apiName>Description</apiName>
            <definition>primitive://String</definition>
            <masterLabel>Description</masterLabel>
            <referenceName>Input:Description</referenceName>
            <required>false</required>
        </inputs>

        <primaryModel>sfdc_ai__DefaultGPT4OmniMini</primaryModel>
        <status>Published</status>
    </templateVersions>
</GenAiPromptTemplate>
```

---

## Example 2 — recordSummary with Flow Data Provider

```xml
<?xml version="1.0" encoding="UTF-8"?>
<GenAiPromptTemplate xmlns="http://soap.sforce.com/2006/04/metadata">
    <description>Enriched Case summary with customer data from a Flow</description>
    <masterLabel>Case Summary Enriched</masterLabel>
    <relatedEntity>Case</relatedEntity>
    <type>einstein_gpt__recordSummary</type>
    <visibility>Global</visibility>
    <isOverridable>false</isOverridable>

    <templateVersions>
        <content>Summarize this customer case:
Subject: {!$Input:Case.Subject}
Description: {!$Input:Case.Description}
Priority: {!$Input:Case.Priority}

Enriched data from our system:
{!$Flow:CaseEnrichmentFlow.Prompt}</content>

        <inputs>
            <apiName>objectToSummarize</apiName>
            <definition>SOBJECT://Case</definition>
            <masterLabel>Case to summarize</masterLabel>
            <referenceName>Input:Case</referenceName>
            <required>true</required>
        </inputs>

        <templateDataProviders>
            <definition>flow://CaseEnrichmentFlow</definition>
            <referenceName>Flow:CaseEnrichmentFlow</referenceName>
            <parameters>
                <definition>SOBJECT://Case</definition>
                <isRequired>true</isRequired>
                <parameterName>objectToSummarize</parameterName>
                <valueExpression>{!$Input:Case}</valueExpression>
            </parameters>
        </templateDataProviders>

        <primaryModel>sfdc_ai__DefaultGPT4Omni</primaryModel>
        <status>Published</status>
    </templateVersions>
</GenAiPromptTemplate>
```

---

## Example 3 — Flex with Apex Data Provider

```xml
<?xml version="1.0" encoding="UTF-8"?>
<GenAiPromptTemplate xmlns="http://soap.sforce.com/2006/04/metadata">
    <description>Next Best Action recommendation enriched via Apex</description>
    <masterLabel>NBA Recommendation</masterLabel>
    <type>einstein_gpt__flex</type>
    <visibility>Global</visibility>
    <isOverridable>false</isOverridable>

    <templateVersions>
        <content>Based on this account profile, generate a sales action recommendation.

Account information:
- Name: {!$Input:Account.Name}
- Industry: {!$Input:Account.Industry}
- Annual Revenue: {!$Input:Account.AnnualRevenue}

CRM data enriched by our system:
{!$Apex:AccountEnrichmentProvider.Prompt}</content>

        <inputs>
            <apiName>Account</apiName>
            <definition>SOBJECT://Account</definition>
            <masterLabel>Account</masterLabel>
            <referenceName>Input:Account</referenceName>
            <required>true</required>
        </inputs>

        <templateDataProviders>
            <definition>invocable://AccountEnrichmentProvider</definition>
            <referenceName>Apex:AccountEnrichmentProvider</referenceName>
            <parameters>
                <definition>SOBJECT://Account</definition>
                <isRequired>true</isRequired>
                <parameterName>inputRecord</parameterName>
                <valueExpression>{!$Input:Account}</valueExpression>
            </parameters>
        </templateDataProviders>

        <primaryModel>sfdc_ai__DefaultBedrockAnthropicClaude45Sonnet</primaryModel>
        <status>Published</status>
    </templateVersions>
</GenAiPromptTemplate>
```

---

## Example 4 — Flex with Einstein Search / RAG

```xml
<?xml version="1.0" encoding="UTF-8"?>
<GenAiPromptTemplate xmlns="http://soap.sforce.com/2006/04/metadata">
    <description>Answer a customer question using RAG on the knowledge base</description>
    <masterLabel>Knowledge RAG Answer</masterLabel>
    <type>einstein_gpt__flex</type>
    <visibility>Global</visibility>
    <outputLanguageMode>UserLanguage</outputLanguageMode>
    <isOverridable>false</isOverridable>

    <templateVersions>
        <content>You are an expert customer support assistant.
Customer question: {!$Input:CustomerQuestion}

Here are the relevant knowledge articles:
{!$EinsteinSearch:KnowledgeRetriever.results}

Answer the customer's question based only on these articles. Be concise and accurate.</content>

        <inputs>
            <apiName>CustomerQuestion</apiName>
            <definition>primitive://String</definition>
            <masterLabel>Customer Question</masterLabel>
            <referenceName>Input:CustomerQuestion</referenceName>
            <required>true</required>
        </inputs>

        <templateDataProviders>
            <definition>invocable://getEinsteinRetrieverResults/KnowledgeRetriever</definition>
            <referenceName>EinsteinSearch:KnowledgeRetriever</referenceName>
            <parameters>
                <definition>primitive://String</definition>
                <isRequired>true</isRequired>
                <parameterName>searchText</parameterName>
                <valueExpression>{!$Input:CustomerQuestion}</valueExpression>
            </parameters>
            <parameters>
                <definition>primitive://List&lt;String&gt;</definition>
                <isRequired>false</isRequired>
                <parameterName>outputFieldNames</parameterName>
                <valueExpression>["Chunk","Record_Id","Data_Source"]</valueExpression>
            </parameters>
        </templateDataProviders>

        <primaryModel>sfdc_ai__DefaultGPT4Omni</primaryModel>
        <status>Published</status>
    </templateVersions>
</GenAiPromptTemplate>
```

---

## Example 5 — Versioning (Updating a Published Template)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<GenAiPromptTemplate xmlns="http://soap.sforce.com/2006/04/metadata">
    <description>Template with version history</description>
    <masterLabel>My Template</masterLabel>
    <type>einstein_gpt__flex</type>
    <visibility>Global</visibility>

    <!-- RULE: The FIRST version in the file = ACTIVE version -->
    <!-- RULE: activeVersionIdentifier must point to this version -->
    <!-- RULE: Do NOT include activeVersionIdentifier on first deployment (SF generates it) -->

    <!-- VERSION 2 — ACTIVE (new version, FIRST) -->
    <templateVersions>
        <content>Improved prompt version.
Context: {!$Input:Context}
Question: {!$Input:Question}</content>
        <inputs>
            <apiName>Context</apiName>
            <definition>primitive://String</definition>
            <referenceName>Input:Context</referenceName>
            <required>true</required>
        </inputs>
        <inputs>
            <apiName>Question</apiName>
            <definition>primitive://String</definition>
            <referenceName>Input:Question</referenceName>
            <required>true</required>
        </inputs>
        <primaryModel>sfdc_ai__DefaultGPT4Omni</primaryModel>
        <!-- Deploy as Published for immediate activation -->
        <status>Published</status>
        <!-- versionIdentifier: omitted → SF generates automatically -->
    </templateVersions>

    <!-- VERSION 1 — HISTORY (keep, DO NOT modify) -->
    <templateVersions>
        <content>Initial prompt version. Context: {!$Input:Context}</content>
        <inputs>
            <apiName>Context</apiName>
            <definition>primitive://String</definition>
            <referenceName>Input:Context</referenceName>
            <required>true</required>
        </inputs>
        <primaryModel>sfdc_ai__DefaultGPT4OmniMini</primaryModel>
        <status>Published</status>
        <!-- Existing versionIdentifier from the org — retrieved via sf project retrieve -->
    </templateVersions>
</GenAiPromptTemplate>
```

---

## Example 6 — fieldCompletion

```xml
<?xml version="1.0" encoding="UTF-8"?>
<GenAiPromptTemplate xmlns="http://soap.sforce.com/2006/04/metadata">
    <description>Automatically generates a summary for the Quick_Summary__c field on a Case</description>
    <masterLabel>Case Quick Summary Field</masterLabel>
    <relatedEntity>Case</relatedEntity>
    <relatedField>Case.Quick_Summary__c</relatedField>
    <type>einstein_gpt__fieldCompletion</type>
    <visibility>Global</visibility>

    <templateVersions>
        <content>Generate a short summary (2-3 sentences) for this case:
Subject: {!$Input:Case.Subject}
Description: {!$Input:Case.Description}
Status: {!$Input:Case.Status}</content>

        <inputs>
            <apiName>objectToComplete</apiName>
            <definition>SOBJECT://Case</definition>
            <masterLabel>Case</masterLabel>
            <referenceName>Input:Case</referenceName>
            <required>true</required>
        </inputs>

        <primaryModel>sfdc_ai__DefaultGPT4OmniMini</primaryModel>
        <status>Published</status>
    </templateVersions>
</GenAiPromptTemplate>
```

---

## DeveloperName Naming Rules

| Rule | Correct Example | Incorrect Example |
|------|----------------|------------------|
| Max 40 characters | `Case_Summary_Enriched` | `Case_Summary_Enriched_With_Flow_And_Apex` |
| No hyphens | `NBA_Recommendation` | `NBA-Recommendation` |
| No special characters | `Account_Briefing_v2` | `Account Briefing (v2)` |
| No `__c` suffix | `My_Template` | `My_Template__c` |
| Underscores allowed | `Case_Email_Draft_EN` | — |

<!-- Parent: sf-ai-prompt-template/SKILL.md -->
# Data Providers — Exhaustive Guide

Data providers enrich the prompt context with dynamic data before the LLM call.
They execute **before** the model is called — their output is injected into the prompt via merge fields.

---

## 1. Apex Invocable Method

### Principle
An Apex class annotated with `@InvocableMethod` is called as a data provider. It receives the template inputs and returns a `Prompt` String that is injected into the content.

### Required Apex Annotation

```apex
@InvocableMethod(
    label='Account Enrichment Provider'
    description='Enriches account data for the prompt'
    // For a specific Flex template:
    capabilityType='FlexTemplate://MyTemplate_DeveloperName'
    // For all templates of a given type:
    // capabilityType='PromptTemplateType://einstein_gpt__recordSummary'
    // capabilityType='PromptTemplateType://einstein_gpt__fieldCompletion'
    // capabilityType='PromptTemplateType://einstein_gpt__salesEmail'
)
public static List<Response> enrichData(List<Request> requests) {
    List<Response> responses = new List<Response>();
    for (Request req : requests) {
        Response res = new Response();
        // Enrichment logic
        Account acc = [SELECT Name, Industry, AnnualRevenue,
                              (SELECT Id, Amount, StageName FROM Opportunities ORDER BY Amount DESC LIMIT 3)
                       FROM Account WHERE Id = :req.inputRecord.Id];
        res.Prompt = buildPromptContext(acc);
        responses.add(res);
    }
    return responses;
}

// IMPORTANT: The output variable MUST be named "Prompt"
public class Response {
    @InvocableVariable(required=true)
    public String Prompt;
}

public class Request {
    @InvocableVariable(required=true)
    public Account inputRecord;  // matches the SOBJECT//Account input

    @InvocableVariable
    public String additionalContext;  // matches a primitive//String input
}

private static String buildPromptContext(Account acc) {
    String ctx = 'Account: ' + acc.Name + '\n';
    ctx += 'Industry: ' + acc.Industry + '\n';
    ctx += 'Annual Revenue: ' + acc.AnnualRevenue + '\n';
    if (!acc.Opportunities.isEmpty()) {
        ctx += 'Recent Opportunities:\n';
        for (Opportunity opp : acc.Opportunities) {
            ctx += '- ' + opp.StageName + ': ' + opp.Amount + '\n';
        }
    }
    return ctx;
}
```

### Apex Data Provider XML

```xml
<templateDataProviders>
    <!-- Syntax: invocable://ApexClassName -->
    <!-- With namespace: invocable://namespace__ClassName -->
    <definition>invocable://AccountEnrichmentProvider</definition>

    <!-- referenceName: used in the {!$Apex:...} merge field -->
    <referenceName>Apex:AccountEnrichmentProvider</referenceName>

    <parameters>
        <definition>SOBJECT://Account</definition>
        <isRequired>true</isRequired>
        <parameterName>inputRecord</parameterName>  <!-- Name of the @InvocableVariable in Request -->
        <valueExpression>{!$Input:Account}</valueExpression>
    </parameters>
    <parameters>
        <definition>primitive://String</definition>
        <isRequired>false</isRequired>
        <parameterName>additionalContext</parameterName>
        <valueExpression>{!$Input:Context}</valueExpression>
    </parameters>
</templateDataProviders>
```

**Merge field in the content:**
```
{!$Apex:AccountEnrichmentProvider.Prompt}
```

### Critical Points — Apex Data Provider

- The Apex class must be deployed **before** the template
- `capabilityType` binds the class to a specific template or type — without it, the class won't appear in Prompt Builder
- The output variable **must** be named `Prompt` (case sensitive)
- The class is treated as a callout (governor limits: 100 callouts/transaction)
- For tests: use the delegate/mock pattern (see [deployment.md](deployment.md))

---

## 2. Flow (Template-Triggered Prompt Flow)

### Principle
A Flow of type **"Template-Triggered Prompt Flow"** is called as a data provider. It can access the CRM, Data Cloud, external APIs, and returns a `Prompt` variable (String).

### Creating the Flow
1. In Flow Builder → New Flow → **Template-Triggered Prompt Flow**
2. This Flow type has access to template inputs as input variables
3. Use the **"Add Prompt Instructions"** element to build the output text (cumulative)
4. The `Prompt` output variable is automatically created

**Flow data provider capabilities:**
- Full access to CRM data (SOQL via Get Records)
- Data Cloud integration
- External API calls via Apex actions
- Complex conditional logic
- Rich text formatting for the prompt

### Flow Data Provider XML

```xml
<templateDataProviders>
    <!-- Syntax: flow://FlowApiName -->
    <!-- With namespace: flow://namespace__FlowApiName -->
    <definition>flow://CaseEnrichmentFlow</definition>

    <!-- referenceName: used in the {!$Flow:...} merge field -->
    <referenceName>Flow:CaseEnrichmentFlow</referenceName>

    <parameters>
        <definition>SOBJECT://Case</definition>
        <isRequired>true</isRequired>
        <parameterName>objectToSummarize</parameterName>  <!-- Flow input variable name -->
        <valueExpression>{!$Input:Case}</valueExpression>
    </parameters>
    <!-- Optional String parameters -->
    <parameters>
        <definition>primitive://String</definition>
        <isRequired>false</isRequired>
        <parameterName>additionalInstructions</parameterName>
        <valueExpression>{!$Input:Instructions}</valueExpression>
    </parameters>
</templateDataProviders>
```

**Merge field in the content:**
```
{!$Flow:CaseEnrichmentFlow.Prompt}
```

### Multiple Flow Output Variables

If the Flow returns multiple variables, they are all accessible:
```
{!$Flow:CaseEnrichmentFlow.SummaryText}
{!$Flow:CaseEnrichmentFlow.RelatedDataContext}
```

### Critical Points — Flow Data Provider

- The Flow must be **Activated** before the template is deployed
- Deploy the Flow **before** the template (deployment order)
- A "Template-Triggered" Flow is NOT the same as a standard auto-launched Flow
- Flow input variables = names of `parameterName` in the XML

---

## 3. Einstein Search / RAG (Dynamic Retriever)

### Principle
Retrieves relevant document chunks from an Einstein Search index and injects them into the prompt for Retrieval-Augmented Generation (RAG). Ideal for responses based on a knowledge base, internal documents, etc.

### Prerequisites
- Einstein Search configured in the org with a **Search Index** (Retriever)
- Retriever name available in Setup → Einstein Search → Search Indexes
- **Change sets not supported** — deploy via SF CLI only

### RAG Data Provider XML

```xml
<templateDataProviders>
    <!-- Syntax: invocable://getEinsteinRetrieverResults/RetrieverName -->
    <!-- Retriever name = API name of the configured Einstein Search index -->
    <definition>invocable://getEinsteinRetrieverResults/KnowledgeArticle_Retriever</definition>

    <!-- referenceName: EinsteinSearch:RetrieverName -->
    <referenceName>EinsteinSearch:KnowledgeArticle_Retriever</referenceName>

    <!-- Required parameter: search text -->
    <parameters>
        <definition>primitive://String</definition>
        <isRequired>true</isRequired>
        <parameterName>searchText</parameterName>
        <valueExpression>{!$Input:CustomerQuestion}</valueExpression>
    </parameters>

    <!-- Optional parameter: fields to return -->
    <parameters>
        <definition>primitive://List&lt;String&gt;</definition>
        <isRequired>false</isRequired>
        <parameterName>outputFieldNames</parameterName>
        <!-- Possible values: Chunk, Record_Id, Key_Qualifier_Record_Id, Data_Source, Internal_Organization -->
        <valueExpression>["Chunk","Record_Id","Data_Source"]</valueExpression>
    </parameters>

    <!-- Optional parameter: number of results -->
    <parameters>
        <definition>primitive://Integer</definition>
        <isRequired>false</isRequired>
        <parameterName>maxResults</parameterName>
        <valueExpression>5</valueExpression>
    </parameters>
</templateDataProviders>
```

**Available merge fields:**
```
{!$EinsteinSearch:KnowledgeArticle_Retriever.results}     → all formatted results
{!$EinsteinSearch:KnowledgeArticle_Retriever.Chunk}       → chunk content
{!$EinsteinSearch:KnowledgeArticle_Retriever.Record_Id}   → source record IDs
{!$EinsteinSearch:KnowledgeArticle_Retriever.Data_Source} → data source
```

### Complete RAG Example

```
You are an expert support assistant.

Customer question: {!$Input:CustomerQuestion}

Here are the relevant knowledge articles:
{!$EinsteinSearch:KnowledgeArticle_Retriever.results}

Instructions:
1. Answer only based on the provided articles
2. If the answer is not in the articles, say so clearly
3. Cite sources when relevant
4. Be concise and accurate
```

---

## 4. Related List

### Principle
Retrieves records from a related list of a Salesforce object.

### Related List Data Provider XML

```xml
<templateDataProviders>
    <definition>invocable://getRelatedList</definition>
    <referenceName>RelatedList:CaseComments</referenceName>

    <parameters>
        <definition>primitive://String</definition>
        <isRequired>true</isRequired>
        <parameterName>parentRecordId</parameterName>
        <valueExpression>{!$Input:Case.Id}</valueExpression>
    </parameters>
    <parameters>
        <definition>primitive://String</definition>
        <isRequired>true</isRequired>
        <parameterName>relatedListId</parameterName>
        <valueExpression>CaseComments</valueExpression>  <!-- API name of the related list -->
    </parameters>
</templateDataProviders>
```

**Merge field:**
```
{!$RelatedList:Case.CaseComments.Records}
```

---

## 5. Template Chaining (via Intermediate Flow)

### Principle
Direct template chaining is not natively supported in XML.
Recommended pattern: an **intermediate Flow** invokes the first template and passes its output as input to the second.

### Architecture

```
Template A (main)
  └── Data Provider: Flow:ChainFlow
        └── ChainFlow (Template-Triggered Prompt Flow)
              └── Action: Invoke Template B
                    └── Template B (sub-template)
```

### Flow Implementation

1. In the intermediate Flow (Template-Triggered Prompt Flow):
   - Add an **Action** of type **Prompt Template**
   - Select Template B
   - Map inputs
   - Store the output in a String variable
   - Use **Add Prompt Instructions** with this variable as instruction

2. In Template A:
   ```xml
   <templateDataProviders>
       <definition>flow://ChainFlow</definition>
       <referenceName>Flow:ChainFlow</referenceName>
       ...
   </templateDataProviders>
   ```

---

## 6. Combining Multiple Data Providers

Multiple providers can be combined in a single template:

```xml
<templateVersions>
    <content>Analyze this case:

Enriched CRM data: {!$Apex:CaseDataProvider.Prompt}

Relevant knowledge articles: {!$EinsteinSearch:KnowledgeRetriever.results}

Recent comments: {!$Flow:CaseCommentsFlow.Prompt}

Generate a resolution recommendation.</content>

    <inputs>
        <apiName>Case</apiName>
        <definition>SOBJECT://Case</definition>
        <referenceName>Input:Case</referenceName>
        <required>true</required>
    </inputs>

    <!-- Provider 1: Apex -->
    <templateDataProviders>
        <definition>invocable://CaseDataProvider</definition>
        <referenceName>Apex:CaseDataProvider</referenceName>
        <parameters>
            <definition>SOBJECT://Case</definition>
            <isRequired>true</isRequired>
            <parameterName>inputRecord</parameterName>
            <valueExpression>{!$Input:Case}</valueExpression>
        </parameters>
    </templateDataProviders>

    <!-- Provider 2: Einstein Search RAG -->
    <templateDataProviders>
        <definition>invocable://getEinsteinRetrieverResults/KnowledgeRetriever</definition>
        <referenceName>EinsteinSearch:KnowledgeRetriever</referenceName>
        <parameters>
            <definition>primitive://String</definition>
            <isRequired>true</isRequired>
            <parameterName>searchText</parameterName>
            <valueExpression>{!$Input:Case.Subject}</valueExpression>
        </parameters>
    </templateDataProviders>

    <!-- Provider 3: Flow -->
    <templateDataProviders>
        <definition>flow://CaseCommentsFlow</definition>
        <referenceName>Flow:CaseCommentsFlow</referenceName>
        <parameters>
            <definition>SOBJECT://Case</definition>
            <isRequired>true</isRequired>
            <parameterName>objectToProcess</parameterName>
            <valueExpression>{!$Input:Case}</valueExpression>
        </parameters>
    </templateDataProviders>

    <primaryModel>sfdc_ai__DefaultGPT4Omni</primaryModel>
    <status>Published</status>
</templateVersions>
```

---

## Provider Summary Table

| Provider | definition syntax | referenceName | Merge field | Prerequisites |
|----------|-------------------|---------------|-------------|---------------|
| Apex Invocable | `invocable://ClassName` | `Apex:ClassName` | `{!$Apex:ClassName.Prompt}` | Class deployed + `capabilityType` |
| Flow | `flow://FlowApiName` | `Flow:FlowApiName` | `{!$Flow:FlowApiName.Prompt}` | Flow activated + Template-Triggered type |
| Einstein Search | `invocable://getEinsteinRetrieverResults/RetrieverName` | `EinsteinSearch:RetrieverName` | `{!$EinsteinSearch:RetrieverName.results}` | Search Index configured, CLI only |
| Related List | `invocable://getRelatedList` | `RelatedList:ObjectName` | `{!$RelatedList:Object.List.Records}` | — |
| Chaining | Via intermediate Flow | Via Flow | Via Flow | Template B deployed before A |

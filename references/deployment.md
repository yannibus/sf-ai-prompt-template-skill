<!-- Parent: sf-ai-prompt-template/SKILL.md -->
# Deployment, Tests, and Debugging — GenAiPromptTemplate

---

## Prerequisites Before Any Deployment

| Prerequisite | Command / Action |
|-------------|-----------------|
| API version ≥ 60.0 in `sfdx-project.json` | `"sourceApiVersion": "66.0"` |
| Einstein Generative AI enabled | Setup → Einstein Setup → Einstein Generative AI: ON |
| Permission set `Prompt Template Manager` | `sf org assign permset --name PromptTemplateManager --target-org alias` |
| Permission set `Prompt Template User` (invokers) | `sf org assign permset --name PromptTemplateUser --target-org alias` |
| LLM model activated | Setup → Einstein Setup → AI Models → Activate the model |
| Dependencies deployed first | Apex → Flow → Objects/Fields → **Template** |

---

## Mandatory Deployment Order

```
1. Custom Objects and Fields (relatedEntity, relatedField)
2. Apex classes (data providers @InvocableMethod)
3. Flows (Template-Triggered data providers)
4. GenAiPromptTemplate  ← HERE
5. Flows that invoke the template (not data providers, but consumers)
6. GenAiFunction / GenAiPlugin
7. BotVersion (if agent)
8. sf agent publish + sf agent activate
```

**If order is not respected** → error `We can't find an action with the name and action type that you specified`

---

## package.xml

### Minimal (template only)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>MyTemplate</members>
        <name>GenAiPromptTemplate</name>
    </types>
    <!-- CRITICAL: must match the target org version -->
    <version>66.0</version>
</Package>
```

### Complete (template + dependencies + agent)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <!-- Templates -->
    <types>
        <members>*</members>
        <name>GenAiPromptTemplate</name>
    </types>
    <!-- Standard Salesforce template activation (pilot/standard SF) -->
    <types>
        <members>*</members>
        <name>GenAiPromptTemplateActv</name>
    </types>
    <!-- Agent metadata -->
    <types>
        <members>*</members>
        <name>GenAiFunction</name>
    </types>
    <types>
        <members>*</members>
        <name>GenAiPlugin</name>
    </types>
    <types>
        <members>*</members>
        <name>GenAiPlannerBundle</name>
    </types>
    <!-- Flow data providers -->
    <types>
        <members>*</members>
        <name>Flow</name>
    </types>
    <!-- Apex data providers -->
    <types>
        <members>*</members>
        <name>ApexClass</name>
    </types>
    <version>66.0</version>
</Package>
```

---

## SF CLI Commands

### Deploy

```bash
# Deploy from manifest
sf project deploy start \
  --manifest manifest/package.xml \
  --target-org myAlias \
  --wait 30

# Deploy a specific template
sf project deploy start \
  --metadata "GenAiPromptTemplate:MyTemplate" \
  --target-org myAlias \
  --wait 30

# Validate without deploying (dry run)
sf project deploy start \
  --manifest manifest/package.xml \
  --target-org myAlias \
  --dry-run \
  --wait 30
```

### Retrieve

```bash
# Retrieve all templates
sf project retrieve start \
  --metadata GenAiPromptTemplate \
  --target-org myAlias

# Retrieve a specific template
sf project retrieve start \
  --metadata "GenAiPromptTemplate:MyTemplate" \
  --target-org myAlias

# Retrieve with package.xml
sf project retrieve start \
  --manifest manifest/package.xml \
  --target-org myAlias
```

### Post-deployment Verification

```bash
# Verify the template is deployed
sf project retrieve start \
  --metadata "GenAiPromptTemplate:MyTemplate" \
  --target-org myAlias

# List templates in the org
sf data query \
  --query "SELECT DeveloperName, MasterLabel, Type__c FROM GenAiPromptTemplate" \
  --target-org myAlias \
  --use-tooling-api 2>/dev/null || echo "Use Prompt Builder UI to verify"
```

---

## Scratch Org Configuration

### project-scratch-def.json

```json
{
    "orgName": "My Demo Org",
    "edition": "Developer",
    "features": ["Einstein1AIPlatform"],
    "settings": {
        "einsteinGptSettings": {
            "enableEinsteinGptPlatform": true
        }
    }
}
```

### Post-scratch Org Creation

```bash
# Assign required permission sets (even for sysadmin!)
sf org assign permset --name PromptTemplateManager --target-org myScratch
sf org assign permset --name PromptTemplateUser --target-org myScratch

# Verify Einstein activation
sf org open --target-org myScratch
# → Setup → Einstein Setup → verify Generative AI is ON
```

---

## Known Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Property 'outputLanguageMode' not valid in version 65.0` | `sfdx-project.json` or `package.xml` on v65, org on v66 | Upgrade both to `66.0` |
| `Prompt Template Type is not valid` | Deprecated type (`caseSummary`) or invalid type | Use a valid v66 type |
| `Element {overridable} invalid at this location` | Changeset to newer org | Use SF CLI — do not use change sets |
| `Required field is missing: entryDialog` | Outdated `@salesforce/plugin-deploy-retrieve` CLI plugin | `sf plugins install @salesforce/plugin-deploy-retrieve` |
| `'DYW2v9Uc...=_1' is not a valid value for xsd:int` | `versionIdentifier` hash copied from another org (hash vs int format) | Deploy with `status: Draft`, activate manually in target org |
| `INSUFFICIENT_ACCESS on GenAiPromptTemplate` | `Prompt Template Manager` permission missing on deploy user | Assign the permission set before retrieve AND deploy |
| `We can't find an action with the name...` (NotFound in reference) | Flow references a not-yet-deployed template **OR** template retrieved without permission | 1. Deploy the template FIRST. 2. Assign `Prompt Template Manager` before any retrieve. 3. Re-retrieve the Flow after fixing |
| `These entities are not supported: [GenAiPromptTemplate]` | 2GP managed package without Einstein feature enabled | Add `Einstein1AIPlatform` in the build scratch org + `packageMetadataAccess` in `sfdx-project.json` |
| `Failure to create template: We couldn't validate the prompt template` | LLM model not activated in target org, or `relatedEntity` does not exist | Check Einstein Setup → AI Models + existence of the object |
| Changeset fails for templates with Retrievers | Change sets do not support Search Index / Retriever metadata | Use SF CLI or Gearset/Copado — never change sets for RAG |
| Previous versions disappear after update | Partial Metadata API update (only new version sent) | Send the COMPLETE structure with ALL existing versions |
| `Metadata API received improper input... Load of metadata from db failed` | Corrupted Flex templates retrieved via wildcard `*` | List templates explicitly in `package.xml` (no wildcard) |

---

## Versioning Strategy for Deployments

### Golden Rule: NEVER copy versionIdentifiers between orgs

The `versionIdentifier` (base64 hash + `_N`) is **org-specific**. It is automatically regenerated by SF upon deployment.

### First Deployment to a New Org

```xml
<!-- Do NOT include activeVersionIdentifier or versionIdentifier -->
<GenAiPromptTemplate ...>
    ...
    <templateVersions>
        <content>...</content>
        <status>Published</status>
        <!-- No versionIdentifier here → SF generates it -->
    </templateVersions>
</GenAiPromptTemplate>
```

### Updating a Template Already Published in the Org

1. **Retrieve first** to get existing `versionIdentifiers`:
   ```bash
   sf project retrieve start --metadata "GenAiPromptTemplate:MyTemplate" --target-org myAlias
   ```

2. Add the new version **FIRST** in the retrieved file

3. Deploy with the **COMPLETE** structure (all versions)

```xml
<GenAiPromptTemplate ...>
    <!-- VERSION 2 — ACTIVE (new, FIRST) -->
    <templateVersions>
        <content>Improved prompt content...</content>
        <status>Published</status>
        <!-- No versionIdentifier → SF generates it -->
    </templateVersions>

    <!-- VERSION 1 — HISTORY (kept as-is with its hash) -->
    <templateVersions>
        <content>Original content...</content>
        <status>Published</status>
        <versionIdentifier>DYW2v9UcOjEUClCioh...=_1</versionIdentifier>  <!-- retrieved hash -->
    </templateVersions>
</GenAiPromptTemplate>
```

---

## Tests

### Approach 1: Preview in Prompt Builder UI

- **Preview** button in the Workspace
- Generates a real LLM response (non-deterministic)
- Metrics automatically evaluated: Goal Completion, Style/Tone, Toxicity, Relevance, Consistency, Bias, Factual Accuracy

### Approach 2: Preview via Apex (without LLM call)

```apex
// Resolves merge fields without sending to the LLM
// Validates: inputs, data providers, expressions
promptInput.isPreview = true;
ConnectApi.EinsteinPromptTemplateGenerationsRepresentation result =
    ConnectApi.EinsteinLLM.generateMessagesForPromptTemplate('MyTemplate', promptInput);
// result.prompt = resolved text with merge fields replaced
// result.generations = empty (no LLM call)
```

### Approach 3: Apex Test with SeeAllData=true (not recommended for CI)

```apex
@IsTest(SeeAllData=true)
static void testPromptInvocation() {
    // Requires a real Published template in the test org
    // Not recommended for CI/CD — use the Mock pattern instead
    String result = PromptTemplateInvoker.invokeTemplate('MyTemplate', '5001000000000001', null);
    System.assertNotEquals(null, result);
}
```

### Approach 4: Delegate/Mock Pattern (RECOMMENDED)

Abstract the ConnectApi call behind an interface to enable stubbing without `SeeAllData`.

```apex
// Interface
public interface IPromptService {
    String generate(String templateName, String recordId);
}

// Production
public class PromptService implements IPromptService {
    public String generate(String templateName, String recordId) {
        // ... ConnectApi.EinsteinLLM.generateMessagesForPromptTemplate(...)
    }
}

// Mock for tests
@IsTest
public class PromptServiceMock implements IPromptService {
    public String generate(String templateName, String recordId) {
        return 'Mocked AI response for testing';
    }
}

// Usage in test (without SeeAllData=true)
@IsTest
static void testWithMock() {
    MyController.promptService = new PromptServiceMock();
    // Test business logic without a real LLM call
    Test.startTest();
    String result = MyController.processRecord('5001000000000001AAA');
    Test.stopTest();
    System.assertEquals('Expected behavior', result);
}
```

### Approach 5: REST Test (Postman / curl)

```bash
# Get an access token
ACCESS_TOKEN=$(sf org display --target-org myAlias --json | jq -r '.result.accessToken')
INSTANCE_URL=$(sf org display --target-org myAlias --json | jq -r '.result.instanceUrl')

# Invoke the template
curl -X POST \
  "${INSTANCE_URL}/services/data/v66.0/einstein/prompt-template/MyTemplate/generations" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "inputParams": {
        "Input:Case": { "id": "5001000000000001AAA" }
    },
    "isPreview": false,
    "additionalConfig": { "numGenerations": 1 }
  }'
```

---

## Known Limitations — 2GP Managed Packages

`GenAiPromptTemplate` **is not natively supported in 2GP managed packages**.

**Workaround**: Unlocked package or separate deployment outside the package.

For ISVs distributing templates:
- Use a dedicated **unlocked package** for templates
- Or provide post-installation scripts to deploy templates separately

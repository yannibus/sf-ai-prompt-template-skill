<!-- Parent: sf-ai-prompt-template/SKILL.md -->
# Available LLM Models — API v66 (Spring '26)

Value to use in the `<primaryModel>` field of the XML.

## Default Recommendation

| Use Case | Recommended Model |
|----------|-----------------|
| General use, controlled cost | `sfdc_ai__DefaultGPT4OmniMini` |
| Maximum quality, complex reasoning | `sfdc_ai__DefaultGPT4Omni` |
| EU Data Residency + quality | `sfdc_ai__DefaultBedrockAnthropicClaude45Sonnet` |
| Strict Trust Layer compliance | Any Bedrock Anthropic model |
| High-quality multilingual | `sfdc_ai__DefaultBedrockAnthropicClaude45Sonnet` |
| Very large context window | `sfdc_ai__DefaultBedrockAnthropicClaude45Opus` |

---

## Amazon Bedrock (within the Salesforce Trust Boundary)

Operate entirely within the Salesforce Trust Boundary — data never transmitted outside Salesforce.

| Model | API Name | Notes |
|-------|----------|-------|
| Amazon Nova Lite | `sfdc_ai__DefaultBedrockAmazonNovaLite` | Fast, economical |
| Amazon Nova Pro | `sfdc_ai__DefaultBedrockAmazonNovaPro` | Quality/cost balance |
| Anthropic Claude Haiku 4.5 | `sfdc_ai__DefaultBedrockAnthropicClaude45Haiku` | Fast, economical |
| Anthropic Claude Sonnet 4.5 | `sfdc_ai__DefaultBedrockAnthropicClaude45Sonnet` | **Recommended EU/Trust** |
| Anthropic Claude Sonnet 4.6 | `sfdc_ai__DefaultBedrockAnthropicClaude46Sonnet` | Latest Sonnet version |
| Anthropic Claude Opus 4.5 | `sfdc_ai__DefaultBedrockAnthropicClaude45Opus` | Very high quality |
| Anthropic Claude Opus 4.6 (Beta) | `sfdc_ai__DefaultBedrockAnthropicClaude46Opus` | Beta |
| Anthropic Claude Opus 4.7 (Beta) | `sfdc_ai__DefaultBedrockAnthropicClaude47Opus` | Beta |
| Anthropic Claude Sonnet 4 | `sfdc_ai__DefaultBedrockAnthropicClaude4Sonnet` | Previous version |
| NVIDIA Nemotron Nano 30B (Beta) | `sfdc_ai__DefaultBedrockNvidiaNemotronNano330b` | Specialized reasoning |

---

## OpenAI / Azure OpenAI

**Geo-aware** models automatically route based on the org's region (EU data residency compatible).

| Model | API Name | Geo-aware | Notes |
|-------|----------|:---------:|-------|
| GPT-4o | `sfdc_ai__DefaultGPT4Omni` | ✅ | High general quality |
| GPT-4o Mini | `sfdc_ai__DefaultGPT4OmniMini` | ✅ | **Recommended default** — good quality/cost ratio |
| OpenAI GPT-4o Mini (direct) | `sfdc_ai__DefaultOpenAIGPT4OmniMini` | ❌ | Not geo-aware |
| GPT-4 (legacy) | `sfdc_ai__DefaultOpenAIGPT4` | ❌ | Seen in older deployments |
| GPT 4.1 | `sfdc_ai__DefaultGPT41` | ✅ | |
| GPT 4.1 Mini | `sfdc_ai__DefaultGPT41Mini` | ✅ | |
| GPT 5 | `sfdc_ai__DefaultGPT5` | ✅ | |
| GPT 5 Mini | `sfdc_ai__DefaultGPT5Mini` | ✅ | |
| GPT 5.1 | `sfdc_ai__DefaultGPT51` | ✅ | |
| GPT 5.2 | `sfdc_ai__DefaultGPT52` | ✅ | |
| GPT 5.4 | `sfdc_ai__DefaultGPT54` | ✅ | |
| O3 | `sfdc_ai__DefaultO3` | ✅ | Advanced reasoning |
| O4 Mini | `sfdc_ai__DefaultO4Mini` | ✅ | Fast reasoning |

---

## Google Vertex AI

| Model | API Name | Notes |
|-------|----------|-------|
| Gemini 2.5 Flash | `sfdc_ai__DefaultVertexAIGemini25Flash001` | Fast |
| Gemini 2.5 Flash Lite | `sfdc_ai__DefaultVertexAIGemini25FlashLite001` | Ultra-fast |
| Gemini 2.5 Pro | `sfdc_ai__DefaultVertexAIGeminiPro25` | High quality |
| Gemini 3 Flash | `sfdc_ai__DefaultVertexAIGemini30Flash` | |
| Gemini 3 Pro (Beta) | `sfdc_ai__DefaultVertexAIGeminiPro30` | Retiring Apr 2026 |
| Gemini 3.1 Flash Lite (Beta) | `sfdc_ai__DefaultVertexAIGemini31FlashLite` | |
| Gemini 3.1 Pro (Beta) | `sfdc_ai__DefaultVertexAIGeminiPro31` | |

---

## Embedding Models (for Einstein Search / RAG)

| Model | API Name |
|-------|----------|
| Azure OpenAI Ada 002 | `sfdc_ai__DefaultAzureOpenAITextEmbeddingAda_002` |
| OpenAI Ada 002 | `sfdc_ai__DefaultOpenAITextEmbeddingAda_002` |

---

## Constraints and Limits

| Constraint | Detail |
|-----------|--------|
| Data masking enabled | Limits to **65,536 tokens** for all models |
| Bedrock Anthropic | Operate within Trust Boundary — data never transmitted outside SF |
| BYOLLM | Uses 30% fewer Einstein Requests vs managed models |
| Geo-aware models | Automatic routing based on org region (EU data residency compatible) |
| Availability | Verify that the model is activated in Setup → Einstein Setup in the target org |

---

## Check Available Models in an Org

```bash
# Via SOQL — lists activated models
sf data query \
  --query "SELECT DeveloperName, MasterLabel, IsActive FROM GenAiModelDefinition" \
  --target-org myAlias \
  --use-tooling-api
```

**If the model is not in the list** → go to Setup → Einstein Setup → AI Models → Activate the desired model.

---

## Custom Model (BYOLLM)

If the org uses a model configured via BYOLLM (Bring Your Own LLM):
- The API name is defined during configuration in Setup → AI Models
- Format is typically: `sfdc_ai__Custom_OrgName_ModelName`
- Check the exact DeveloperName via the SOQL query above

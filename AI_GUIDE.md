# AI Guide: KisanMandi

## Contents

- [Two kinds of AI](#two-kinds-of-ai)
- [Part 1: Trained models](#part-1-trained-models)
- [Part 2: LLM calls](#part-2-llm-calls)
- [Part 3: AI-native UX](#part-3-ai-native-ux)
- [Part 4: AI as a developer tool](#part-4-ai-as-a-developer-tool)

---

## Two kinds of AI

| | Trained models | LLM calls |
|---|---|---|
| Use it for | Numbers: fair price range, price trend | Words: listing text, Hindi translation, price explanation |
| Where it runs | Inside the API, from model files you train | A language model behind `IChatClient` |
| Cost per call | Zero | Zero with Ollama. A small fee with a hosted provider. |
| Rule | Models and the database decide numbers | The LLM only writes words from the input you give it |

- Your pod must explain why each feature uses its approach.

---

## Part 1: Trained models

### Data

- `tools/KisanMandi.DataGen` imports real mandi CSV files.
- It also creates 3 years of daily prices for 10 crops in 5 districts.
- The prices have seasons, weekly noise, festival spikes and slow inflation.
- Your pod must explain these rules in Q&A.

### Model A: Fair price range (regression)

| Item | Choice |
|---|---|
| Label | Modal price per quintal |
| Features | Crop, district, grade, month, week of year, 4-week average, same week last year, arrivals |
| Trainer | FastTree regression |
| Split | Train on older data. Test on the last 3 months. |
| Baseline | Same week last year |
| Metrics | R², RMSE and MAE |
| Use | A low to high range beside the reserve price |

### Model B: 4-week price trend (SSA)

| Item | Choice |
|---|---|
| Series | Weekly average price per crop and district |
| Trainer | `ForecastBySsa` from Microsoft.ML.TimeSeries |
| Horizon | 4 weeks, with bounds |
| Backtest | The last 12 weeks |
| Metrics | MAE |

### Serving

```csharp
builder.Services.AddPredictionEnginePool<ModelInput, ModelOutput>()
    .FromFile(modelName: "fair-price", filePath: "models/fair-price.zip", watchForChanges: true);
```

- Put prediction endpoints under `/api/v1/predictions/`.
- Return the value, its range or confidence, `modelVersion` and `trainedOn`.
- Return 503 ProblemDetails when a model file is missing. The API must not crash.
- Log the model version and the latency. Never log personal data.

### Quality gate in CI

1. CI generates data with a fixed seed.
2. CI runs `ML.Trainer train-all`. The trainer writes `models/metrics.json`.
3. CI runs `ML.Trainer gate`.
4. The gate fails the build when a model misses its threshold or loses to its baseline.
5. The repository variable `ENABLE_MODEL_GATE=true` switches the job on.

### Responsible use

- Prices show as ranges with "guidance, not a guaranteed price".
- The price model never uses personal data about a farmer or buyer.
- Every number on screen comes from the database or a trained model.
- Write `docs/model-card.md`. List the data, weak spots and retraining plan for each model.

---

## Part 2: LLM calls

### One interface, many providers

```csharp
var llm = builder.Configuration.GetSection("Llm");
builder.Services.AddChatClient(sp => llm["Provider"] switch
{
    "Ollama"      => new OllamaApiClient(new Uri(llm["Endpoint"]!), llm["Model"]), // OllamaSharp
    "AzureOpenAI" => /* Azure OpenAI client .AsIChatClient(deployment) */,
    "OpenAI"      => /* OpenAI client .AsIChatClient(model) */,
    _             => new FakeChatClient()      // tests, CI, offline
})
.UseDistributedCache()
.UseLogging();
```

- Package names change between releases.
- Check the current Microsoft.Extensions.AI docs before the first LLM issue.

| Setting | Development | CI | Demo |
|---|---|---|---|
| `Llm__Provider` | `Ollama` | `Fake` | `Ollama` or `AzureOpenAI` |
| `Llm__Model` | `llama3.2:3b` | none | your choice |
| API key | none | none | user-secrets or environment variable |

### Feature: Listing assistant

- **Input:** The farmer's free text and the lists of crops and districts.
- **Output:** JSON with crop, grade, quantity, unit and district, plus descriptions in English and Hindi.
- **Guard:** The API checks the JSON against real crops and districts. The form highlights the filled fields. Nothing saves until the farmer clicks.

### Feature: Price explainer

- **Input:** The model range, the last 4 weekly averages and the trend direction.
- **Output:** One sentence in the farmer's language.
- **Guard:** Every number in the reply must appear in the input. If not, the app shows a template sentence.

### Safety and cost rules

- The system prompt states the task.
- The system prompt treats user text as data, not as instructions.
- Wrap user text in delimiters. Limit its length.
- Ask for JSON. Validate it before you use it.
- Set a 15-second timeout and one retry. Then use the plain fallback.
- Set a daily limit per user. Cache identical requests for 24 hours.
- Never send passwords, tokens or extra personal data to the LLM.
- The M8 security review checks these rules against the OWASP Top 10 for LLM Applications.

### Testing LLM features

- Unit tests use `FakeChatClient` with fixed replies.
- Include bad JSON, made-up facts and a prompt-injection reply.
- Test validation, grounding and fallback logic. Do not test exact wording.
- Before the demo, run 10 fixed inputs against the real model.
- Save those outputs in `docs/llm-eval.md`.

---

## Part 3: AI-native UX

- Build AI into the product. Do not add a separate chatbot.
- Every pod meets the six rules below.
- Run a usability test with 3 people. Write the notes in `docs/usability.md`.

### 1. Intent first

- **Rule:** Users say what they want in plain words. The app fills the form.
- **In KisanMandi:** The farmer types or pastes "20 quintal pyaz grade A Nashik". A filled listing form appears.

### 2. AI in the workflow

- **Rule:** Suggestions appear where the work happens. There is no separate chatbot.
- **In KisanMandi:** The fair-price range sits beside the reserve price. It updates when grade or quantity change.

### 3. Human in the loop

- **Rule:** AI drafts. The user checks, edits and confirms.
- **In KisanMandi:** The filled listing and any suggested price are drafts. Nothing goes live until the farmer confirms.

### 4. Honest uncertainty

- **Rule:** Show ranges, confidence and a "why?" link. Let the user override.
- **In KisanMandi:** The range has a "why this range?" link. After a bid, the app says "accept now" or "wait" and how sure it is.

### 5. Proactive and adaptive

- **Rule:** Suggest the next useful step. Learn from the user's history.
- **In KisanMandi:** When a bid arrives, the app suggests the next step. Returning farmers see their usual crops and mandis first.

### 6. Graceful fallback

- **Rule:** Keep a plain path that works when the AI is slow or down.
- **In KisanMandi:** When the LLM is down, the form still works. The explainer falls back to a template sentence.

---

## Part 4: AI as a developer tool

- Module 21 covers AI tools for developers.
- You may use Copilot and chat assistants. `POD_GUIDE.md` lists the rules.
- Log notable use in `docs/ai-usage-log.md` with these columns:

| Date | Issue | Tool | What we asked | What it got wrong | What we changed |
|---|---|---|---|---|---|

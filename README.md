# Laptop Review Sentiment LLM

A Langflow project for analyzing laptop online reviews, sentiment, summaries, and product/business action items.

The bundled Langflow flow is **`Customer Feedback Sentiment Analyzer`**. It contains a connected pipeline; it is not only a starter template. No trained model, provider API key, or credentials are included.

## Contents

| Path | Description |
| --- | --- |
| `Customer Feedback Sentiment Analyzer.json` | Langflow flow export. |
| `laptop_online_review.csv` | Laptop review dataset. |
| `README.md` | Project documentation. |

## Dataset

`laptop_online_review.csv` contains **1,001 reviews**.

### Columns

| Column | Description |
| --- | --- |
| Empty first CSV header / `Unnamed: 0` | Original row number. The raw CSV header has an empty first field; `pandas.read_csv` names it `Unnamed: 0`. |
| `Product_name` | Product name and, in many rows, product specifications. |
| `Review` | Customer review text. |
| `Rating` | Numeric rating on a **1–5** scale. |

Checked properties of the bundled CSV:

- 1,001 data rows;
- 108 unique `Product_name` values;
- 673 unique `Review` values;
- no missing `Product_name`, `Review`, or `Rating` values;
- rating distribution:
  - `1`: 57
  - `2`: 8
  - `3`: 58
  - `4`: 238
  - `5`: 640

`Rating` can be used as weak ground truth for sentiment evaluation. The bundled Langflow prompts analyze review text; they do not explicitly use `Rating` unless it is present in the CSV content passed to the first LLM. No rating-to-sentiment mapping is enforced. If one is used, document it separately; a common example is `1–2 = negative`, `3 = neutral`, `4–5 = positive`.

Review the reviews for personal data and check source permission/license before publishing or reusing them. No original dataset source or license is recorded in this repository.

## Langflow flow

### Export information

- **Flow name:** `Customer Feedback Sentiment Analyzer`
- **Flow ID:** `3d767fe5-1f00-41ae-ad16-61044e0faed1`
- **Tags:** `classification`
- **Description in export:** `Sample Project IBM Data`
- **Last tested version recorded in export:** Langflow `1.14.0`
- **Component count:** 6 active components plus instructional note nodes
- **Connected edge count:** 5

The bundled `File` component's previously selected uploaded-file reference has been cleared so it can be used in a fresh Langflow instance. Select or upload `laptop_online_review.csv` in Langflow; a repository-local CSV path is not attached automatically. If local-file access is restricted, use Langflow's upload feature rather than pointing the component at an arbitrary server path.

### Pipeline

```text
File.message
  → Prompt Template-1u39m.text
  → LanguageModelComponent-0rANW.input_value
  → Prompt Template-KbIjS.summary
  → LanguageModelComponent-8c65l.input_value
  → ChatOutput-vNIAq.input_value
```

More precisely, `Prompt Template-1u39m` produces `prompt` output for LLM 1; `LanguageModelComponent-0rANW` produces `text_output`; `Prompt Template-KbIjS` produces `prompt` output for LLM 2; `LanguageModelComponent-8c65l` produces `text_output`; `Chat Output` receives it.

### Stage 1: summary and sentiment

`Prompt Template-1u39m` receives the input as `{text}`. It instructs the first LLM to inspect `Unnamed: 0`, `Product_name`, `Review`, and `Rating`, then produce, in Indonesian:

- a cohesive `summary`;
- `sentiment`: `Positive`, `Neutral`, or `Negative`.

The prompt requests specific output fields, but it does not itself force provider-side JSON schema enforcement. Do not assume valid JSON unless the connected model/provider or an added output parser enforces it.

### Stage 2: action items

`Prompt Template-KbIjS` receives Stage 1 output as `{summary}` and asks the second LLM for structured, concrete, prioritized action items for product, development, QC, vendor, pricing, packaging, delivery, or customer-experience improvement. Its requested return shape in the prompt is illustrative text:

```text
* {summary}
* [action_item]
* [sentiment]
```

No strict JSON output parser is connected. The final Chat Output returns the second LLM's output; callers must validate structure if structured output is required.

### Model configuration

Both LLM components use:

- **Provider:** `Google Generative AI`
- **Model:** `gemini-4-hydrogen`
- **API key field:** `api_key`, currently empty
- `stream`, `temperature`, `max_tokens`, `system_message`, provider-specific base URL/project fields, and related options are component settings

Configure `api_key` in Langflow or provide provider credentials through Langflow/global provider configuration. Never commit API keys. Verify that `gemini-4-hydrogen` is available for your account and Langflow version; change provider/model if needed.

## Run in Langflow

1. Start Langflow and open `http://127.0.0.1:7860`.
2. Import `Customer Feedback Sentiment Analyzer.json`.
3. In **Read File**, select or upload `laptop_online_review.csv`.
4. Configure the LLM provider credentials for both **Language Model** components.
5. Check that both components use a supported provider/model.
6. Test with a small CSV sample or a small instruction before running all **1,001** reviews.
7. Review outputs for accuracy, hallucinations, language, privacy, and correct sentiment labels before using results operationally.

For repeated/large runs, check provider quotas, rate limits, token limits, cost, privacy terms, and whether sending review data to an external LLM is permitted.

## Requirements

- Langflow `1.14.0` or a compatible newer version; the export records Langflow `1.14.0` as its last tested version.
- Langflow's `File`, `Prompt Template`, `LanguageModelComponent`, and `ChatOutput` components.
- Credentials and access for the configured LLM provider.
- No standalone Python requirements are pinned because this repository contains no separate Python application.

## Security and repository hygiene

- Do not commit API keys, tokens, passwords, `.env` files, Langflow secrets, or provider service-account keys.
- Keep provider credentials in environment variables or Langflow secrets/configuration.
- The CSV can contain personal or commercially sensitive content; check consent, privacy, retention, and license requirements.
- Scan changes for secrets before pushing.
- Keep generated caches, virtual environments, logs, temporary exports, and uploaded files out of Git.

## Local clone

```powershell
git clone https://github.com/indra-syah-putra/laptop-review-sentiment-llm.git
cd laptop-review-sentiment-llm
```

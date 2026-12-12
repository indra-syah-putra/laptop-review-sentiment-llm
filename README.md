# Laptop Review Sentiment LLM

A Langflow starter project for sentiment analysis on laptop online reviews.

This repository contains a review dataset and an exported Langflow flow template. It does **not** include a trained sentiment model, a connected LLM pipeline, provider credentials, or a standalone Python package.

## Contents

| Path | Description |
| --- | --- |
| `laptop_online_review.csv` | Laptop reviews with product names, review text, and numeric ratings. |
| `laptop_review_sentiment_analysis.json` | Langflow flow export named `Sentiment Analysis (STARTER)`. |
| `README.md` | Project documentation. |

## Dataset

`laptop_online_review.csv` contains **1,001 reviews**. The CSV has an empty first column containing original row numbers, followed by:

| Column | Description |
| --- | --- |
| `Product_name` | Product name and, in many rows, product specifications. |
| `Review` | Review text. |
| `Rating` | Numeric rating on a **1–5** scale. |

Checked properties of the bundled CSV:

- 1,001 data rows;
- 108 unique `Product_name` values;
- 673 unique `Review` values;
- no missing `Product_name` values;
- no missing `Review` values;
- no missing `Rating` values;
- rating distribution:
  - `1`: 57
  - `2`: 8
  - `3`: 58
  - `4`: 238
  - `5`: 640

The `Rating` column can be used as weak ground truth for sentiment evaluation. No sentiment mapping or label derivation is encoded in the bundled flow. If numeric ratings are converted to sentiment classes, document the mapping used; a common example is `1–2 = negative`, `3 = neutral`, `4–5 = positive`, but that mapping is not part of this project.

Review the reviews for personal data and check the source's permission/license before publishing or reusing them. No source or license for the original dataset is recorded in this repository.

## Langflow flow

The exported Langflow project:

- **Name:** `Sentiment Analysis (STARTER)`
- **Tags:** `classification`
- **Description:** `Sample Project Data`
- **Last tested version recorded in export:** `1.7.2`
- **Flow ID:** `2601eaae-bcaa-42e2-8328-d6321a3b14e2`

The bundled flow currently contains instructional `noteNode` nodes only; `data.edges` is empty. The notes indicate where to add components, but no read-file, prompt, language-model, or chat-output components are connected. Verify compatibility and component names against the Langflow version you use.

### Suggested setup

1. Start Langflow and open `http://127.0.0.1:7860`.
2. Import `laptop_review_sentiment_analysis.json`.
3. Add a read-file component and select `laptop_online_review.csv`, or test with individual review text.
4. Add a prompt template for sentiment analysis. Relevant columns are `Product_name`, `Review`, and optionally `Rating`.
5. Add an LLM component and configure your model provider. Keep API keys in Langflow/provider configuration or environment variables; never commit them.
6. Add a chat/output component and connect the components.
7. Test with a small sample before running all 1,001 reviews.

Example prompt shape:

```text
Analyze the sentiment of the laptop review.
Return only valid JSON in this shape:
{"sentiment": "positive|negative|neutral", "confidence": 0.0, "reason": "short explanation"}

Product: {Product_name}
Review: {Review}
```

Adjust the placeholder syntax required by your Langflow version. If only one review per run is used, remove `Product_name` or `Review` placeholders that are not connected.

## Requirements

- Langflow; the flow records Langflow `1.7.2` as its last tested version, but a compatible newer version may also work.
- Credentials for the LLM provider you connect, such as an API key configured outside this repository.
- No Python requirements are pinned because this repository does not contain standalone Python code.

## Security and repository hygiene

- Do not commit API keys, tokens, passwords, `.env` files, or Langflow secrets.
- Keep provider credentials in environment variables or Langflow's secret/configuration store.
- Check dataset privacy, consent, and licensing before publishing.
- Run a secret scan before pushing changes.

## Suggested local workflow

```powershell
git clone https://github.com/indra-syah-putra/laptop-review-sentiment-llm.git
cd laptop-review-sentiment-llm
```

After configuring the flow in Langflow, keep generated caches, virtual environments, logs, and exported secrets out of Git.

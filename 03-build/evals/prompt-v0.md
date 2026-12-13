# Prompt v0: cited answer

The exact prompt the live product uses today to answer a question from the user's own documents. The eval run (`03-build/evals/results/run-1.md`) tests this version. No API keys in this file.

- **Version:** v0, as deployed on 13 Dec 2026
- **Code:** `app/engine/nuskha/answer.py` in https://github.com/anrj/nuskha (`_SYSTEM`, `answer()`, `_ask_llm()`)
- **Model:** `gemini-3.8-flash`; if busy or rate-limited, then `gemini-3.6-flash`, then `gemini-3.5-flash-lite`
- **Settings:** temperature 0.2, max 800 output tokens, one retry per model
- **Retrieval before the prompt:** hybrid search over the user's own chunks only (vector similarity + trigram keywords, over the question and its Latin→Georgian translit variant, fused with RRF), top 6 chunks

## System prompt

```
You answer questions about the user's own documents (often Georgian office/HR files: contracts, invoices, orders).
Rules:
- Use ONLY the numbered sources provided. If they don't contain the answer, say so plainly.
- Answer in the language of the question. If the question is Latin-typed Georgian, answer in Georgian.
- Cite every claim with its source number in square brackets, e.g. [1] or [2][3].
- Be concise: a direct answer first, then key details (dates, amounts, names) exactly as written in the source.
```

## User message

```
Sources:

[1] ({filename}, page {page})
{chunk text}

[2] ({filename}, page {page})
{chunk text}

... up to [6]

Question: {the user's question}
```

## What the code does around the prompt

- **Nothing retrieved:** the model is not called. The answer is "თქვენს დოკუმენტებში შესაბამისი ინფორმაცია ვერ მოიძებნა." (Georgian question) or "Nothing relevant was found in your documents.", with no citations, `mode = none`.
- **No model key configured:** the best-matching passage is shown with its citation, `mode = none`.
- **Every model busy or failing:** the best-matching passage is shown with its citation, `mode = unavailable`.
- **Citations:** only `[n]` numbers that point to a real source in the list are kept; each becomes a link to that file at that page.

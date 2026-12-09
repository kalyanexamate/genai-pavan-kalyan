# Day 01 — FilingLens kickoff

## 1. How FilingLens answers a question

FilingLens helps an equity research analyst look up figures in SEC annual and quarterly reports. For example, an analyst might ask, “What total net sales did Apple report for fiscal year 2024?”

- The API receives the question from the user and returns the answer.
- The vector database helps find relevant passages from the filings, even when the question and the filing use slightly different wording.
- The LLM gateway sends the question and the retrieved passages to the language model.
- The model uses those passages to write an answer. The answer should include the exact amount, its unit, the fiscal period, and a citation to the filing and page.
- A cache can reuse an earlier answer when the same question is asked and the underlying data is still current.

## 2. How filings are prepared for search

- A queue holds filing-processing jobs. A worker takes a job from the queue and processes it in the background.
- The worker extracts text and tables, breaks content into smaller pieces, and attaches details such as company, filing type, fiscal period, and source location.
- An embedding represents each piece of text as numbers so the system can search by meaning.
- Financial tables need special care. A value can belong to a different year or be reported in millions. The table headers and units need to stay with the value so the system can interpret it correctly.

## 3. How I can check whether the answer is reliable

- Tracing shows what happened for one question. If the answer gives the wrong figure, I can check whether the system retrieved the wrong filing, read the wrong table column, or used the evidence incorrectly.
- Evaluation measures quality across a set of questions. For FilingLens, both the amount and the fiscal period must match the expected answer.
- Some questions have no answer in the planned documents. For example, historical filings cannot tell us the actual revenue Apple will report in fiscal year 2030. FilingLens should explain that the result is unavailable.

## Day 1 work completed

- Created the GitHub repository and wrote the FilingLens project brief in `README.md`.
- Saved 10 user questions in `docs/QUESTIONS.md`, including one unanswerable question.
- Added `.env` to `.gitignore`.

## Blocker

The Excel mentioned a GitHub template but did not include a link. I created a standard repository and added the Day 1 files manually.

## Time spent


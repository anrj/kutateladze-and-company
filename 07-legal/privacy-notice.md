# Privacy notice

Written with `app/engine/nuskha/schema.sql` (database tables) and `03-build/analytics/event-schema.md` (events) open. Every column and event property that holds something about a person has a row.

Nuskha has no accounts. Each browser gets a random ID (`nuskha.uid`, stored in the browser's local storage); that ID is what keeps one person's documents apart from another's.

## What we hold

| What we hold | Why | Where it lives | Who can see it | How long |
|---|---|---|---|---|
| Anonymous browser ID (`owner_id` in every table; `nuskha.uid` in local storage) | To keep your documents yours: search, answers and file links only ever use your own ID | Your browser; our database (Neon Postgres, EU region) | You (your browser); our team members with database access | Until you clear your browser's storage; the rows tied to it stay until deleted (see below) |
| Original files you upload (`documents.storage_key`) | So the cited source opens at the right page | File storage (Cloudflare R2) | You, through a signed link that expires; our team with storage access | Until you delete the document in the app: the file is deleted with it |
| File name, type, size, page count (`documents.filename`, `content_type`, `size_bytes`, `page_count`, `chunk_count`, `georgian_ratio`, `legacy_font_fixed`, `status`, `error`) | To list your documents and show whether each one is ready | Our database | You; our team with database access | Until you delete the document |
| The text of your documents, split into passages, and their embeddings (`chunks.text`, `chunks.norm`, `chunks.embedding`) | So a question can find the right passage | Our database; the text is also sent to Google Gemini to compute embeddings (see below) | You (in answers); our team with database access; Google, while processing | Until you delete the document: passages are deleted with it |
| Your questions and the answers (`questions.question`, `answer`, `citations`, `mode`, `latency_ms`) | To show the answer, to limit questions per hour, and to measure answer speed (our SLO) | Our database; each question is sent to Google Gemini with up to 6 passages | Our team with database access; Google, while processing | Kept after the document is deleted: there is no delete for questions yet (known gap, see below) |
| Which cited source you opened (`source_opens`: document, page, time) | To count our north star: answers people checked against the source | Our database | Our team with database access | Until you delete the document |
| Usage events: `document_uploaded`, `document_indexed`, `answer_returned`, `question_asked`, `source_opened`, with IDs, counts, file type, page, timings (never file names, document text or question text) | To see where people stop in the journey and whether the product works | PostHog (EU cloud), tied to your anonymous browser ID | Our team members invited to the PostHog project; a dashboard showing totals only is shared by link | Up to 12 months |
| Automatic browser data from PostHog: page views, clicks (including the text of the button or element clicked), browser, operating system, approximate location from your IP (IP addresses are anonymized) | Page views and clicks show where the page confuses people | PostHog (EU cloud) | Our team | Up to 12 months |

**What our AI feature sends out of our product:** to Google Gemini (`generativelanguage.googleapis.com`): the text of each passage of a document you upload (to compute its embedding), and for each question, the question plus up to 6 matching passages from your own documents. Nothing is removed first: names, amounts and ID numbers in your documents are sent as written. We use Gemini's free tier, where Google's terms allow it to use submitted content to improve its products. Do not upload documents you are not allowed to share with Google.

**How to ask us to delete your data:** delete a document in the app to remove its file, passages and source opens immediately. For anything else (your questions, PostHog events), write to kutateladze.davit@kiu.edu.ge (read by Davit Kutateladze, team member) from the browser you used. Your browser ID is stored in that browser as `nuskha.uid`; we will help you find it, and we delete everything tied to it.

## The consent line

The exact sentence on our page, and where it appears: "ატვირთული დოკუმენტების ტექსტი და შენი კითხვები პასუხის მოსამზადებლად Google Gemini-ს ეგზავნება. ნუ ატვირთავ დოკუმენტებს, რომელთა გაზიარების უფლებაც არ გაქვს." (English: "The text of uploaded documents and your questions is sent to Google Gemini to prepare answers. Do not upload documents you are not allowed to share.") on https://nuskha.tuxa.ge/, inside the upload card, directly under the drop area. Code: `app/web/src/components/UploadPanel.tsx` in https://github.com/anrj/nuskha.

Screenshot or link: https://nuskha.tuxa.ge/ 
Link:`07-legal/consent-line.png`

## What we checked

Six questions, asked of our two busiest flows: **upload a document** and **ask a question, then open the cited source**.

| Question | What could happen | Why it is possible today | What we did, or "known gap" |
|---|---|---|---|
| Who could pretend to be someone else? | Anyone who learns a person's browser ID can read, ask about and delete that person's documents | The random browser ID is the only key, and the same ID is used as the PostHog `distinct_id`, so anyone with access to our PostHog project can see it | Known gap. The ID is a random 32-character value, never shown in the page or in URLs. Fix planned: send PostHog a separate ID, not the access key; real accounts later. |
| What could be changed that should not be? | One user changing or deleting another user's documents | Every change runs with the user's own ID in the query | Delete runs `WHERE id = … AND owner_id = …`; a user can only delete their own documents. File links are signed (HMAC) and expire, so a link cannot be edited to open another file. |
| What could someone do and then deny? | Someone uploads or deletes a document and later says they did not | No accounts, so an action is tied only to an anonymous browser ID | Known gap, accepted for the MVP: the database records the browser ID and the time of every upload, question and source open, but not who the person was. |
| What could the wrong person see? | Another user's documents, or document content leaking to third parties | Search, file links, PostHog autocapture and Google all touch document data | Search and answers are filtered by `owner_id` (tested by `test_owner_isolation`); file links expire, name no user and are sent with `no-referrer`; events carry no file names or text. Known gaps: (1) document text and questions go to Google Gemini on the free tier; (2) PostHog autocapture records the text of clicked elements (seen in 4 of 18 autocapture events so far), which could include a file name or part of an answer; (3) questions and answers stay in the database after their document is deleted. |
| What could be made unavailable? | Someone floods the app with uploads or questions, or the free AI quota runs out, so real users get no answers | The site is public and anonymous; Gemini's free tier has a quota | Questions are capped per browser ID per hour (`MAX_QUESTIONS_PER_HOUR`, 429 response) and uploads by size (`MAX_UPLOAD_MB`). When every model fails, the app still shows the best-matching passage with its citation. Known gap: a script can create new browser IDs to get around the per-ID cap. |
| Who could do more than they are meant to? | A person gets access beyond their own documents | Our team members hold database, file storage and PostHog access | There is no admin role in the app itself; every request needs a browser ID and sees only that ID's data. Known gap: every team member with those logins can read everything in the database, file storage and PostHog; secrets are only in the hosts' environment variables, never in the repository. |

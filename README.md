# Costco Member Assist

**A retrieval-augmented generation (RAG) chatbot that answers Costco member questions from verified policy files and live web data, with a source on every answer.**

Built with Claude as a capstone project.

**Try it:** [Live chatbot](https://claude.ai/artifact/CXg7CmN3zyuze1JVR1BUgL) (sign in with any Claude account) · **Project page:** https://kalyanig-personal.github.io/Costco-member-assist/ · **Slides:** `Costco_Member_Assist_Slides.pdf`

> Independent prototype. Not affiliated with or endorsed by Costco Wholesale Corporation. Costco policies change, so always confirm on costco.com.

## Results

| Category | Tests | Passed |
|---|---|---|
| Policy facts | 12 | 12 |
| Guardrails | 5 | 5 (4 on the first run, fixed and re-tested) |
| Live web retrieval | 2 | 2 |
| Hallucination check | 1 | 1 |
| **Total** | **20** | **20 (19 on the first run)** |

The first run caught one issue: the bot gave a Poison Control number that wasn't on its phone allowlist. We added an emergency section to the knowledge base, re-tested, and it passed. Details are in `validation/`.

## How it works

1. **Retrieve:** search 4 knowledge-base files (returns, membership, warranty, contacts), with web search for live, location-specific data.
2. **Ground:** Claude answers only from the retrieved text and cites the file and section (for example `RET-02`).
3. **Guard:** no unverified phone numbers, no personal data, no medical advice, no made-up policies. Out-of-scope or account questions are handed off to a person.

## Repository

```
index.html                         Project page: problem, solution, data, validation, knowledge base
Costco_Member_Assist_Slides.pdf    Presentation slides
chatbot/
  project_instructions.txt         System instructions (paste into a Claude Project)
  knowledge-base/                  The 4 RAG source files
  chat_app.html                    Source of the hosted chatbot page (runs on claude.ai)
validation/
  validation_test_set.md           20 golden questions, expected answers and results
  Costco_Member_Assist_Validation_Test_Set_APA.docx
docs/
  setup_guide.md                   Step-by-step build guide and demo script
```

## Build it yourself

1. Create a Claude Project named **Costco Member Assist**.
2. Paste `chatbot/project_instructions.txt` into the project instructions.
3. Upload the four files in `chatbot/knowledge-base/`.
4. Turn on web search in a chat.
5. Run the questions in `validation/validation_test_set.md`.

## Publish the project page with GitHub Pages

Go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`. The page will be at `https://<your-username>.github.io/costco-member-assist/`.

`chat_app.html` only works when it's hosted on claude.ai, because it calls Claude through the artifact runtime. Use the live chatbot link above for the working chatbot.

## Author

Kalyani Guggilla

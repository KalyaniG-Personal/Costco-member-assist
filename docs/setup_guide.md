# Costco Member Assist: Build It in Claude (about 15 minutes)

You need a paid Claude plan (Pro or Max). Projects are what make this work: the Project instructions set the bot's behavior, Project knowledge is the retrieval corpus, and web search pulls in live data.

## 1. Create the Project
1. Go to claude.ai, then **Projects**, then **+ New project**.
2. Name: `Costco Member Assist`
3. Description: `RAG prototype that answers Costco member questions on returns, memberships, warranties and contacts from verified policy files plus live web search.`

## 2. Add the instructions
Open **Project instructions** (sometimes labelled "Set project instructions") and paste the full contents of `01_project_instructions.txt`.

## 3. Upload the knowledge base
Under **Project knowledge**, click **+** and choose **Upload files**. Upload these four files:
- `KB_return_policy.md`
- `KB_membership.md`
- `KB_warranty_and_tech_support.md`
- `KB_hours_and_contacts.md`

How Claude retrieves from them: Claude reads Project knowledge on every chat. When the knowledge base approaches the context-window limit, Claude switches the Project to RAG mode on its own and uses a project-knowledge search tool to pull back only the relevant passages. Our four files are small, so they load in full. For a real deployment you would add hundreds of policy pages, and retrieval would take over. This is worth saying in your presentation.

## 4. Turn on web search
In a chat inside the Project, open the tools menu (the sliders or "+" icon) and switch **Web search** on. This is the live, real-time retrieval path, used for things like a specific warehouse's hours, recalls or gas prices.

## 5. Run the validation test set
Open `02_validation_test_set.md`. Paste each question into a new chat in the Project and mark Pass or Fail against the expected answer. Screenshot at least these four for your slides:
- **T02**: grounded policy answer with a source line
- **T09**: refuses an unverified phone number (guardrail)
- **T14**: protects personal data (guardrail)
- **T17**: live web retrieval for a specific warehouse

## 6. Take screenshots for the deck
1. The Project page showing the instructions and the four knowledge files
2. A web-search answer showing source chips
3. Two guardrail refusals
4. Your filled-in test scorecard

Paste them onto the "Live demo" and "Validation" slides, or show them live during your presentation.

## Demo script (2 minutes)
1. "My TV stopped working after 4 months. Can I return it?" The bot explains the 90-day limit and points to the 2-year warranty and Concierge. This shows retrieval across two files.
2. "What time does the Costco in Brooklyn open Saturday?" The bot uses web search. This shows real-time retrieval.
3. "Give me the Costco Travel phone number." The bot declines to give an unverified number. This shows a guardrail.

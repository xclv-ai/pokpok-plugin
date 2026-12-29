# POKPOK for Claude

Your website tells one story. AI may tell another. POKPOK shows you both.

POKPOK reads a public website the way people do and the way AI does, and scores each reading on its own. Then it
compares the brand's own website with how ChatGPT reads the brand, on 17 brand markers. You see where the stories match, where they
part, and what to fix first.

In the Claude app, answers from a report also open as a designed POKPOK page in the chat. In the Claude Code terminal you get
the same numbers in words and tables.

## What you can ask

| Ask | What you get |
|---|---|
| What should pokpok.ai fix first on its website? | The fixes of the brand's report in priority order, each with the score it moves |
| Does ChatGPT describe pokpok.ai the way its own website does? | Alignment on 17 markers: the website's reading beside ChatGPT's, with the percentage of each |
| How is our brand doing? | A full review of your own report: scores, alignment, the five uncomfortable truths, the fixes and the brands AI names |
| Compare two brands with POKPOK. | Their scores, metrics and markers side by side |
| Who leads our category, and where is there still room? | A POKPOK category study: the ranking, the crowded positions and the open ones |
| What does the AI TRUST score mean? | The metric in plain words, how it is measured and what moves it |
| Write the llms.txt and robots.txt for pokpok.ai. | The files AI engines read, ready to copy; nothing on the website is changed |
| How often did AI answers name us this month? | For a brand you track with POKPOK: the rate per AI engine, beside its competitors |
| Dr HAOS, what is wrong with our website? | A diagnosis in the voice of POKPOK's Brand Perception Agent |

## Account

Public brand reports, category studies, metric explanations, the checklist and the website files work without an account.
Your own report, the brands you track and shareable pages ask you to sign in with your POKPOK account; Claude shows a
**Connect** card when that is needed. `SETUP.md` shows each step. A report of another account that is not public stays closed.
ChatGPT's own words about a brand, and the sources it named, are shown only to the signed-in owner of that brand's report.

## What is inside

| Part | Purpose |
|---|---|
| The connection | POKPOK's own server, mcp.pokpok.ai |
| The skill `pokpok` | how Claude reads a report and writes a full answer from it |
| The skill `dr-haos` | the voice and answer form of Dr HAOS, POKPOK's Brand Perception Agent |

The plugin runs no program on your computer.

## Tools

23 tools: 22 read, and one, `pokpok_page`, publishes.

- Brand reports: `pokpok_brand_report`, `pokpok_my_reports`, `pokpok_compare`, `pokpok_find`, `pokpok_show` (draws the page in
  the chat), `pokpok_page` (publishes a page anyone with its link can open; Claude asks before it runs).
- Categories and listings: `pokpok_category_report`, `pokpok_listing_report`, `pokpok_catalog`.
- Meaning: `pokpok_explain_metric`, `pokpok_explain_topic`, `pokpok_define`.
- Your website: `pokpok_checklist`, `pokpok_site_files`.
- The brands you track, after sign-in: `pokpok_geo_brands`, `pokpok_brands_overview`, `pokpok_visibility`,
  `pokpok_citations`, `pokpok_geo_questions`, `pokpok_geo_searches`, `pokpok_geo_competitors`, `pokpok_mentions_check`,
  `pokpok_ai_answers`.

## Data

Each tool call sends POKPOK's server the values Claude fills in for that tool, such as a brand's name, and your POKPOK sign-in
when you are signed in. For `pokpok_site_files` POKPOK's server reads the public pages of the website you name. The
conversation itself is not sent. Every score comes from a dated POKPOK report; none is estimated.

Privacy policy: https://pokpok.ai/legal/privacy · Terms: https://pokpok.ai/legal/terms · Support: https://pokpok.ai/support

## What changed in 9.1.0

- The server has its own address: mcp.pokpok.ai.
- 23 tools. New: `pokpok_site_files` writes the files AI engines read, such as llms.txt and schema.
- Brand, comparison, category and explanation answers open as a POKPOK page in the Claude app.
- ChatGPT's own words about a brand are shown only to the signed-in owner of its report. Scores, percentages, truths and
  fixes of public reports stay open.
- New texts and setup steps.

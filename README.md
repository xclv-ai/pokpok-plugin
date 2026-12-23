# POKPOK for Claude

POKPOK measures how **people** and **AI answer engines** read a brand's web presence, and reports
where the two readings disagree. This plugin connects Claude to POKPOK's stored brand-perception
reports and adds **Dr HAOS**, POKPOK's Brand Perception Agent. In a chat that can draw it (claude.ai,
the Claude desktop app) the answer is drawn **inside the chat as a POKPOK page** (key numbers, cards,
infographics); in the Claude Code terminal you get the same numbers as tables, and a shareable page at
its own address on request.

## What you can ask

Start a new chat and say "with POKPOK" so Claude uses it. Public reports and the explanation tools work straight away;
your own brand, your purchased reports and shareable pages ask you to sign in once (see `SETUP.md`).

| Ask | What you get in the chat |
|---|---|
| Show Georganics with POKPOK. | A POKPOK page: key numbers, the brand card, who AI names instead, how people read the page, the five uncomfortable truths, what to fix first |
| Compare Georganics, banda and Dragon Rouge with POKPOK. | Leaderboard, the people score and the AI score of each brand, the five AI readings side by side |
| Show the top AI-scored brands with POKPOK. | Leaderboard, both scores per brand, every score on one line with the average |
| How is our brand doing? | Your own brand's page or numbers (the signed-in account's own report) |
| Do AI engines describe our brand the way our own website does? | The 17-marker alignment: where the brand's own pages and the AI's reading disagree |
| Who does AI recommend instead of Georganics? | Who AI names, the brand in question in yellow |
| How visible are we in ChatGPT and Gemini this month, and which sites get cited? | For brands you track with POKPOK, read live from the tracker: how often AI answers name the brand, per engine, and the sources AI relies on |
| What does the TRUST metric mean, and how is it scored? | A POKPOK page explaining one POKPOK metric in plain words, with how it is measured |
| Explain AI visibility to me like I am new to it. | A plain-words explanation drawn from POKPOK's documentation (docs.pokpok.ai, read live) |
| Check our site against the AI visibility checklist. | POKPOK's AI visibility checklist as a graded page: what to check, why it matters, what good looks like |
| Dr HAOS, what is wrong with our site? | A diagnosis in Dr HAOS's form: DIAGNOSIS, KEY NUMBERS, EVIDENCE, CONSEQUENCE, PRESCRIPTION, I CAN |

Use any brand name or website instead of Georganics. Claude answers in words beside the page or the
table; ask follow-up questions as normal.

## What's inside

| Part | Purpose |
|---|---|
| `.mcp.json` | the POKPOK remote server, plugin 9 (22 tools: 21 read-only, one that publishes a shareable page) |
| `skills/pokpok/` | when to use POKPOK, which tool reads what, where the in-chat page can be drawn, and the rules the answers follow |
| `skills/dr-haos/` | Dr HAOS's voice and answer form, from the text the live agent on pokpok.ai runs on, without its length limits |
| `SETUP.md` | how the sign-in works in Claude Code and in claude.ai |

The Dr HAOS skill is made from POKPOK's own file for the live agent; it answers when he is asked for by name.

## Install

```
/plugin marketplace add xclv-ai/pokpok-plugin
/plugin install pokpok@pokpok-marketplace
```

Try it from a folder without installing: `claude --plugin-dir <path to this folder>`.

Without the plugin, add the server as a custom connector in Claude: **Settings → Connectors → Add
custom connector**, name `POKPOK`, address
`https://auth.pokpok.ai/functions/v1/pokpok-plugin-8`.

## Accounts and data

Public reports and the three explanation tools need no account. Your own brand, your purchased reports,
the live tracker and shareable pages ask you to sign in once with your POKPOK **email and password** (Claude Code: `/mcp` → `pokpok` → Authenticate; claude.ai: the Connect card; see
`SETUP.md`). A customer's own report ("our
brand") needs a purchase or subscription at [pokpok.ai](https://pokpok.ai). Every number the tools return
is a stored measurement with the date it was measured; the tools never estimate.

Do not press **Sign out** on pokpok.ai while you use POKPOK in Claude: signing out there also
disconnects Claude. Reconnect from the Connect card if that happens.

## Tools (plugin 9)

`pokpok_show` (the POKPOK page inside the chat: one brand, a comparison, a top list, or a page form) ·
`pokpok_brand_report` · `pokpok_compare` · `pokpok_category_report` · `pokpok_listing_report` ·
`pokpok_define` · `pokpok_find` · `pokpok_my_reports` · `pokpok_catalog` (read-only) ·
live from POKPOK's AI-visibility tracker: `pokpok_visibility` · `pokpok_citations` · `pokpok_ai_answers` ·
`pokpok_geo_brands` · `pokpok_geo_questions` · `pokpok_geo_searches` · `pokpok_geo_competitors` ·
`pokpok_mentions_check` · `pokpok_brands_overview` ·
explanations, without sign-in: `pokpok_explain_metric` · `pokpok_explain_topic` · `pokpok_checklist` ·
`pokpok_page` (stores a shareable page and returns its address; needs sign-in; Claude asks before it runs).

Open `https://auth.pokpok.ai/functions/v1/pokpok-plugin-8` in a browser to see the live server version
and when it was built.

## What changed in 9.0.0 (from 8.0.1)

- Answers follow the question that was asked, in Claude's own words and as fully as the question needs.
  A brand report no longer opens a fixed page; POKPOK design elements are drawn where they make the answer
  clearer, and the full page is drawn when the person asks for an overview.
- The page uses POKPOK's own fonts in Claude.
- Same server address and the same 22 tools.

## What changed in 8.0.1

- The pokpok skill no longer asks for a sign-in before public reports and explanations, which need none.
- Two unused pictures removed from the package.

## What changed in 8.0.0 (from 6.0.0)

- Three explanation tools that work without sign-in: one POKPOK metric explained (`pokpok_explain_metric`),
  any topic explained from POKPOK's documentation (`pokpok_explain_topic`), and the AI visibility checklist
  (`pokpok_checklist`). Sign-in is asked only when a tool needs an account.

- One server for ChatGPT and Claude (plugin 8), built on ChatGPT plugin 5.2 as OpenAI accepted it: the
  same twelve tools, minimal answers, no prices; the three AI-visibility tools take the tracker's
  arguments, and 5.2's are still accepted.
- AI visibility is read live from POKPOK's tracker, not from a copy frozen on 2 October; six tracker tools
  added.
- The page drawn in the chat uses POKPOK's own fonts and colours, the word POKPOK in mono, and the
  17-marker map; the people score and the AI score are never drawn against each other (no dumbbell, no
  scatter, no difference).
- The general table tools (`pokpok_query`, `pokpok_fetch`) are no longer offered, as in ChatGPT 5.2.
- The server speaks MCP revision 2026-07-28 beside the older handshake.

## What changed in 6.0.0 (from 1.3.0)

(History. Version 7 no longer draws the dumbbell or a scatter of the people score against the AI score.)

- The server is version 6: in a chat that can draw it, the answer is drawn inside the chat as a POKPOK
  page (`pokpok_show`), laid out by POKPOK from the stored data, with seven graphics (leaderboard, brand
  card, lollipop, dumbbell, strip, heat grid, scatter).
- One brand's report is read in one call (`pokpok_brand_report` with the parts the question needs);
  comparisons, category studies, Amazon listings, AI-visibility tracking, cited sources and the AI
  answers word for word each have a tool of their own; `pokpok_define` explains every marker, metric
  and scale.
- Dr HAOS: his voice and answer form, as a skill.

Privacy policy: https://pokpok.ai/legal/privacy · Terms: https://pokpok.ai/legal/licensing ·
Support: https://pokpok.ai/support

---
name: find-leads
description: Find and score local business leads on Google Maps with MapSieve, for example "find roofers in Dallas with no website". Use when the user wants new prospects from a Maps search, or wants to review, filter or save MapSieve leads.
---

# Find leads with MapSieve

MapSieve does the Maps capture and scoring. The user's MapSieve Chrome extension runs the search in their own browser. You plan the search, read the results and explain them. Do not scroll Google Maps yourself with a browser tool to collect businesses: the extension is faster, cheaper and more reliable.

## Language

- Reply in the language the user writes in: answers, tables, reports and questions.
- Keep business names, addresses, Maps links and quoted reviews exactly as they appear.
- For Google Maps searches, keep the user's own words for the business type and place (for example "dentista en Madrid" or "Zahnarzt Berlin"). Do not translate them to English: Maps finds local listings best in the local language.
- Write outreach or review replies in the language the user asks for; otherwise use the language of the business's own website or reviews, and say which you chose.

## Before the search

1. If this is the first MapSieve call in the conversation, call `mapsieve_start_here` and read what is available right now. Never promise a search the tools say is unavailable.
2. You need a business type and a specific place (city or neighbourhood, plus state or country when the name is ambiguous). Ask once if either is missing. Do not guess a location.
3. Pick a result limit. Default 100 (the whole search, up to Maps' limit); the maximum is 100. Larger searches use more of the user's daily MapSieve limit.
4. If the user wants a number of *prospects* ("30 dentists in 10001 who could be my clients"), search for more than that, usually 100, because many businesses will not qualify. Agree the criteria first (for example: no website, under 4.5 stars, fewer than 50 reviews, slow or insecure site).

## Run it

1. Call `lead_search_start` with `source: "google_maps"`, the query, region, limit and a new idempotency key for this request. Reuse the same key if you retry the same request.
2. If it returns `needs_chrome`: tell the user to open Chrome, sign in to the MapSieve extension with the same account and switch on automatic handoff, then try again. No search was started.
3. If it returns `unavailable`: say why in one sentence. Never switch to Overture or any other source unless the user explicitly asks for it, and label Overture results as open-directory data, not Google Maps.
4. The extension collects the whole Maps search, then opens every listing one by one to read the website, phone, hours and claim status. That takes about 10 seconds per business, so a 100-business search can take 15-20 minutes. Tell the user, then check `research_job_status` about once a minute and report its `progress` (found, checked of total). If the chat reconnects, resume the same job ID instead of starting a new search.

## Read and present the results

1. Read every page of `research_job_results` (follow `nextOffset`).
2. Lead with the best opportunities: name, score, the top two or three reasons (no website, few reviews, low rating, unclaimed profile, slow or insecure site), phone and website.
3. Apply the user's filters yourself from the returned fields, for example "no website" or "under 4 stars".
4. Be exact about coverage: results are a partial set from one Maps search, not every business in the area. Report failed and unattempted rows. A blank field is unknown, not confirmed missing.
5. Missed-call figures are estimates. Always call them "estimated".
6. Emails are candidates found on the business's own website. Never call them verified.
7. Offer the CSV and PDF links from the results. They open for the signed-in MapSieve user.

## Find the real prospects

The first score reads only the Maps profile, so a busy business with a weak website can score 0.

1. From the results, pick the rows that could fit the user's criteria and have a website.
2. Run `website_check` on them, 8 at a time, with the job ID and their Maps URLs. It reads each homepage for security (https), business schema, website platform and ad tags, and rescores those rows.
3. Return only the businesses that meet the criteria, up to the number asked for, each with its reasons.
4. If fewer qualify than asked, say how many and ask before searching a neighbouring area or ZIP. Never start another search without asking.

## Save

To save leads, the user chooses which rows and which shortlist. Use `shortlist_list` to find the shortlist, then `lead_search_save` with the exact Maps URLs (or `all_scored`), the shortlist's current revision and a new UUID idempotency key. If saving is refused for the user's plan, offer the CSV instead.

## Pitch check on the final list

Once the user has the final qualified leads, offer a pitch check so the outreach can name real, verifiable problems:

1. `profile_audit_start` for each chosen lead (its Maps URL as `business`, its category as `keyword`). The extension reads the public Google Business Profile, the newest reviews and the top 3 competitors; the server checks the website for SEO, answers (AEO) and AI search (GEO). No owner access is needed to audit. Run one or two at a time; each takes 1-2 minutes. Poll `extension_task_status`.
2. Optionally `rank_map_start` for the 2-3 best leads: a 5×5 heat map for their main keyword.
3. Optionally `ai_visibility_start` with a buyer's question such as "best dentist in 10001" to see whether ChatGPT, Google AI, Perplexity and others name the business.
4. Summarise per lead: the 2-3 biggest gaps against competitors (for example "7 reviews vs 112 for the top dentist nearby", "no posts", "ChatGPT recommends 3 competitors, not them"). These become the reasons in each email.

Daily limits apply; if a limit is reached, say so and continue with the leads already checked.

## Then

Offer the next step: draft outreach (the research-and-outreach skill), clean the list, or send it to the user's CRM.

- To drop leads from a saved list, confirm which ones with the user, then call `shortlist_remove_leads`.
- To send to GoHighLevel: only after the user asks, confirm the final list, then call `crm_send_prepare` with the shortlist, its revision and the lead IDs. Give the user the link it returns: they press Confirm and send in their MapSieve dashboard. Each lead becomes its own contact and can start their CRM workflows. Check progress with `crm_export_status`. Never say leads were sent until the status shows it.

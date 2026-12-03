---
name: research-and-outreach
description: Research saved MapSieve leads (verify contacts on their websites, read evidence) and draft personalised outreach emails or messages. Use when the user wants to check leads before pitching, or write outreach for MapSieve leads.
---

# Research leads and draft outreach

Work only with leads saved in the user's MapSieve account. Use `lead_list` or `shortlist_list` to find them.

## Language

- Reply in the language the user writes in: answers, tables, reports and questions.
- Keep business names, addresses, Maps links and quoted reviews exactly as they appear.
- For Google Maps searches, keep the user's own words for the business type and place (for example "dentista en Madrid" or "Zahnarzt Berlin"). Do not translate them to English: Maps finds local listings best in the local language.
- Write outreach or review replies in the language the user asks for; otherwise use the language of the business's own website or reviews, and say which you chose.

## Research

1. Pick up to 20 leads at a time, the user's choice or the highest scores.
2. `verify_selected_leads` checks each business's official website for its phone, email and owner name. `research_existing_candidates` enriches leads from their public websites. Each returns a job: follow it with `research_job_status` and `research_job_results`.
3. `lead_evidence` shows what MapSieve knows about one lead and where each fact came from.
4. Never merge two branches that share a name. A contact belongs to a lead only when the branch matches exactly.
5. For a stronger pitch, run `profile_audit_start` on the lead (no owner access needed), and optionally `rank_map_start` and `ai_visibility_start` (see the google-business-profile skill). Use their findings, such as the review gap against the top 3 competitors, missing posts or hours, or not being named by ChatGPT or Google AI, as the concrete problem in the email. Quote the numbers exactly as returned.

## Draft outreach

1. Call `outreach_context` for the chosen leads (up to 20). Write only from the evidence it returns: the lead's real gaps (for example no website, 12 reviews against competitors' 150, an unclaimed profile), a candidate contact and the source.
2. Keep each message short and specific to that business. Lead with one concrete problem and one result the user can deliver. No invented statistics, testimonials or claims about the business.
3. Show the drafts to the user. Save the ones they want with `outreach_draft_save`; saved drafts are not approved or sent.
4. MapSieve never sends messages. If the user wants them sent, use their own connected email tool (for example Gmail or Outlook) and send only the drafts they approved in this chat. Never send without that approval.
5. Only email addresses the business published on its own website or listing. Skip leads without one and say so.
6. Every email must include the sender's business name and postal address and a plain opt-out line, for example "Reply 'no thanks' and I won't contact you again." If someone opts out, do not contact them again.
7. A candidate email is not verified deliverable, and a name on a website is not confirmed ownership. Say so when it matters.

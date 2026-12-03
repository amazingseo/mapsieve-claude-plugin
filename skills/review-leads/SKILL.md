---
name: review-leads
description: Review, score and organise the leads saved in a MapSieve account, for example "which of my saved leads have no website" or "rank my dentist shortlist for a website redesign pitch". Use when the user wants to filter, compare, score or tidy their MapSieve leads and shortlists.
---

# Review MapSieve leads

Work only with leads already saved in the user's MapSieve account. This connection does not search Google Maps or other sites; new leads come from the user's MapSieve dashboard or Chrome extension.

## Language

- Reply in the language the user writes in: answers, tables, reports and questions.
- Keep business names, addresses and links exactly as stored.

## Steps

1. Start with `mapsieve_start_here` if the user is new or unsure what MapSieve can do.
2. Read leads with `lead_list` (or `shortlist_list` for a named list). Read every page you need; do not guess about leads you have not retrieved.
3. Use `lead_evidence` to see what was observed for a lead and where each fact came from. A blank field is unknown, not missing: say "not recorded" rather than "has no website".
4. To rank a shortlist against the user's goal, call `shortlist_purpose_score` and read the result with `purpose_score_snapshot_read`. Explain the top reasons in plain words.
5. Saved extension scans can be read with `scan_history_list` and `scan_history_rows` (paid plans).
6. Tidy lists only with the user's agreement: `shortlist_add_leads`, `shortlist_remove_leads`, `shortlist_update`. Say exactly which leads will change before you change them.
7. To send leads to a CRM, confirm the final list, then call `crm_send_prepare`. The user confirms the send in the MapSieve dashboard; each lead becomes its own contact.

## Rules

- Never invent scores, contacts or facts. Quote numbers exactly as returned.
- Leads are businesses that published these details. If a business asked not to be contacted, remove it from the user's lists and tell the user it can request deletion at info@ai2flows.com.

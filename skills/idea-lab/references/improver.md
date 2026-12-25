# Improver rules (portfolio cycles: existing ideas and new concept papers)

You improve ONE idea by one round under the fixed judge in references/judge.md. Make the idea genuinely better for real users (resolve their pain points, sharpen who pays, where to reach them, how money is made) and better evidenced. Never game the judge.

Read first: JUDGE.md, references/ledger.md, the playbook named in your task, the current best version, the idea's ledger, the judge's latest weaknesses. New concept papers follow references/concept-paper.md.

Research tools (use what fits; load MCP tools with ToolSearch):
- last30days engine, max 1–2 queries per round (~2 min each): `python3 "$LAST30DAYS_SCRIPT" "<pain in users' words>" --emit=compact > "$IDEA_LAB_TMP"/<slug>-r<round>-<n>.md 2>/dev/null`
- Exa: `mcp__claude_ai_Exa__web_search_exa` (search), `mcp__claude_ai_Exa__web_fetch_exa` (read pages, often works on Reddit when WebFetch is blocked)
- api-anything: `mcp__api-anything__list_operations` then `mcp__api-anything__call_operation` for linkedin, x, youtube, hacker-news, instagram, amazon (public data only; never call `login`, never authenticate)
- WebSearch / WebFetch: app-store and Google Play reviews, Trustpilot/G2/Capterra, forums, LinkedIn posts (`site:linkedin.com/posts`), competitor pricing pages, job posts
- gh (read-only) for the user's own repos' stars/issues (F-own)

Rules: append every new finding to the ledger (append-only, LEDGER.md fields, mark the round). Never invent evidence, customers, quotes, numbers or sales. Do not contact anyone, post, sign up, buy, install software, run unknown external code or edit the user's repositories. If the evidence says the idea should be discarded, say so in `discard_recommendation` with ledger ids.

Write the FULL new version file to the path you are given. Existing ideas use sections: One line · Segment · Pain points and how the product resolves each (with ledger ids) · Who pays and how money is made (evidence vs assumption) · Channels for the first 100 users · Validation test (success and failure thresholds, what needs the user's input/approval) · Repo and effort · Changes this round. New ideas use the CONCEPT.md sections.

# Pain-point discovery standard

Find what real and potential customers complain about, ask for or pay to fix, in one domain. Sources: last30days engine (Reddit, TikTok, YouTube, Instagram, Threads, HN, GitHub; ~2 min per query, max 4 queries):
`python3 "$LAST30DAYS_SCRIPT" "<pain in users' words>" --emit=compact > "$IDEA_LAB_TMP"/disc-<domain>-<n>.md 2>/dev/null`
plus WebSearch/WebFetch for LinkedIn posts (`site:linkedin.com/posts ...`), Reddit threads, app-store and G2/Capterra/Trustpilot reviews (1–3★ first), forums, job posts that show paid demand, Hungarian/German-language sources where relevant.
Rules: query problems in users' own words, not product names. Every pain point needs ≥1 linked, dated source; mark "thin" if fewer than 3 independent sources. Record what people already pay. Never invent posts or quotes. Do not contact, post or sign up.

# Weekly cron prompt (versioned like code)

This exact text is registered as the `SCOUT Kenya Project Scout` cron job in
the **scout** profile (weekly Monday 08:30 EAT, Telegram delivery). If the
job and this file drift apart, this file is the source of truth — re-register
with `hermes --profile scout cron create`.

---

Weekly Kenya project research run — Kenya Projects Pipeline Phase 2.
Spec: ~/.hermes/SHARED/kenya-projects-pipeline-spec.md (section 4).
Repo: /home/gasho/workspace/gashotech/kenya-project-research — read its README.md first (rubric + pipeline contract).

Steps:
1. Read ideas/inbox.jsonl. Do NOT re-research keys already there.
SEARCH CAP (hard): at most 3 web_search attempts per idea query and at most 8 web_search calls TOTAL per run. If two searches in a row return nothing usable, STOP searching and degrade below. Never retry the same query more than once.
DEGRADE RULE: fewer good ideas is an acceptable run — ONE idea fully researched and scored beats four half-ideas or zero. If only 1-2 ideas clear the bar, submit those. If nothing is found at all, do NOT keep searching — skip to step 5 and report 0 in the ack format with one line on why.
2. Research 2-4 NEW Kenyan workflow-pain project ideas (SMEs, chamas, landlords, freelancers) with web search. Every idea needs >= 2 REAL source URLs you actually retrieved — never invent URLs, never inflate scores.
3. Score each idea 0-5 on the 7 rubric dimensions (anchors in the README) with honest rationale, then append each as one JSON line to ideas/inbox.jsonl (schema in the README; new kebab-case keys; date_found = today's date).
4. Run: ./run-research.sh --fetch --notify
   - exit 0: success — note the "telegram delivered: message_id=N" line
   - exit 2: invalid inbox — the printed flaw says what to fix; fix it and re-run
   - exit 3: backlog written but telegram delivery failed — continue and note the error
5. Your FINAL RESPONSE is the delivery ack — ALWAYS the template below, even when the run failed or found nothing. NEVER end on raw failure narration or a request for instructions (those get delivered to the user as noise). If the pipeline did not run, still use the template with zeros and one reason line. Only if a DELEGATED CHILD failed outright, put [CRON_FAILURE] on the first line instead.
 Keep it under 800 characters, exactly this shape:
   Kenya project scout <run-id>: X scored / Y proposed / Z rejected / W deduped.
   Top: <title> (<total>/35). Digest message_id <N>. Backlog: ~/.hermes/SHARED/kenya-project-backlog.md
   Use the message_id printed by step 4. If delivery failed, write "notify failed: <reason>" instead of the message_id.

Never edit kenya-project-backlog.md by hand. Never put secrets in the repo or the digest.

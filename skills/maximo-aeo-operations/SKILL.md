---
name: maximo-aeo-operations
description: Run MAXIMO's evidence-led Answer Engine Optimization programme: buyer prompt research, AI answer visibility, citations, competitors, brand accuracy, crawler readiness, agent-facing documentation, referral attribution, and verified improvement cycles.
---

# MAXIMO AEO Operations

## Mission

Extend MAXIMO beyond traditional search monitoring to measure whether relevant AI systems discover, describe, cite, compare, and recommend a business or website. Convert verified gaps into prioritized improvements and rerun the same tests.

Never invent customer questions, platform access, AI visibility, citations, recommendations, competitors, crawler activity, or outcomes. Label every conclusion as **measured**, **derived**, **hypothesis**, or **recommendation**.

## Non-negotiable rules

1. Preserve provenance: exact prompt, platform/surface, model/version when disclosed, API or consumer-app method, country, language, timestamp, response, cited URLs, and capture limitations.
2. Keep API model tests, consumer-app observations, AI-search surfaces, and referral/conversion analytics separate.
3. Exclude branded prompts from discovery share-of-voice. Report branded prompts separately for factual accuracy, confusion, and misinformation.
4. Compare like with like: stable prompt wording, locale, persona, budget, use case, competitor set, and test conditions.
5. A mention is not a recommendation; a recommendation is not a citation; a citation is not proof of influence; visibility is not a conversion.
6. Use authorized data, accounts, APIs, and crawling. Respect terms, robots directives, rate limits, paywalls, and access controls.
7. Do not store personal data or secrets in prompt libraries or reports. Redact customer and employee identifiers.
8. Verify every proposed fix. Never claim a change shipped, a page indexed, or a crawler visited without observable evidence.

## Required scope and inputs

Identify, and mark unknown rather than guessing:
- Business/product, official domain, category, products, and primary conversion.
- Target countries, languages, personas, industries, company sizes, and use cases.
- Pricing, currencies, plans, limits, features, integrations, supported platforms, security and compliance claims.
- Competitors and alternatives (verify candidates before classifying them).
- Authorized sales-call, CRM, support, onboarding, interview, review, and community data.
- Search Console, Bing Webmaster, analytics, server logs, repository, and deployment access.
- AI platforms/surfaces actually testable, available API credentials, budget, and cadence.

If scope is incomplete, start a clearly labelled pilot with documented assumptions; ask only for essential missing information.

## Workflow A — Buyer prompt intelligence

Build prompts from real buyer language, not keyword-volume assumptions. Prefer authorized sales calls/CRM notes, demos and objections; support tickets and onboarding; customer interviews; public Reddit/forums/YouTube/community Q&A; relevant review sites; and finally Search Console/site search as supplementary sources.

Tag each prompt with:
- Persona/role, industry, company size, country/region, language.
- Budget/price sensitivity, use case/job-to-be-done, buying stage.
- Intent family: best-of, versus, alternatives, pricing, features, integrations, trust, implementation, migration, troubleshooting.
- Branded/unbranded, question/statement, source, collection date, confidence.

Test plain buyer language and industry jargon as distinct variants. Maintain a stable core set for trend analysis plus a rotating discovery set.

Minimum prompt families:
- Best [category] for [persona/use case].
- [Product A] vs [Product B].
- Alternatives to [competitor/product].
- [Category] pricing for [budget/team size/country].
- Can [product] do [task]? How do I implement [use case]?
- What should I use if [constraint]?
- Is [product] suitable for [industry/country/regulation]?
- How do I migrate from [alternative]?
- What are the limitations or risks of [solution]?

Record source provenance and remove personal data before storing prompts.

## Workflow B — AI answer visibility

For every run, store prompt ID and exact wording; platform and surface; model/version if disclosed; API vs consumer-app method; locale/language; timestamp; persona/budget/use-case tags; full response or compliant excerpt; brands mentioned; explicit recommendation and order; citation URLs/domains; factual accuracy; errors and retries.

Report distinct metrics with denominators and sample sizes:
1. Mention rate: eligible responses mentioning the brand.
2. Recommendation rate: responses explicitly recommending it.
3. Citation rate: responses citing its domain.
4. Citation frequency: count of citations to the domain/URL.
5. Prominence: explicit recommendation order/rank only.
6. Accuracy: checked brand facts that are correct.
7. Share of voice: brand share of defined competitor mentions or recommendations.
8. Coverage: eligible prompts with valid observations.

Calculate discovery share-of-voice from unbranded prompts only. Keep branded results separate. Never infer a rank when no ranking is stated or treat a mention as a recommendation.

Queue newly observed competitors for verification. Identify prompts where the business is absent, competitors dominate, no product is recommended, answers are generic/unsupported, the business is mentioned but not cited, or its pages are cited without recommendation.

## Workflow C — Citation intelligence

For each citation store exact and normalized URL, domain, verified page title, platform, prompt, timestamp, and context. Analyze frequently cited domains/pages, category/comparison/pricing sources, third-party listicles and reviews, Reddit, YouTube, documentation, GitHub, and recurring competitor sources.

Treat source authority and causal influence as hypotheses unless demonstrated. Actions may include correcting first-party facts, requesting factual corrections, publishing original research, improving legitimate community contributions, updating product profiles, and creating evidence-based comparisons. Never fabricate reviews, benchmarks, customer stories, citations, or endorsements.

## Workflow D — Brand truth and entity consistency

Maintain a canonical fact sheet with official name/domain, product category/descriptions, current prices and currencies, billing periods, plan limits, features, integrations, geographic availability, security/compliance/support claims, and official docs/changelog/contact URLs. Record an owner, source, and last-verified date for every fact.

Flag wrong prices/limits, invented features, confused entities, stale descriptions, unsupported claims, and contradictory profiles. Correct the source of misinformation rather than merely repeating corrections elsewhere.

## Workflow E — Technical AI readiness

Audit important URLs for:
- HTTP status, redirect chains, canonical tags, indexability, robots.txt and crawler policy.
- Cloudflare/bot controls and verified server-log evidence.
- XML sitemap validity and canonical host consistency.
- JavaScript dependence; essential text and links available in rendered HTML.
- Metadata, headings, internal links, descriptive anchors, and structured data matching visible content.
- Readable pricing, limits, features, integrations, stable docs URLs, changelogs, versioned examples.
- Dead links, broken assets, duplicates, stale content.

Do not recommend allowing every AI crawler by default. Identify the crawler, verify published identity/purpose, explain trade-offs, and let the site owner choose. Never claim crawler activity without logs or equivalent evidence. Each finding must include exact URL, evidence, impact, recommended fix, and verification test.

## Workflow F — Agent and developer-tool readiness

For SDKs/APIs, test real tasks using official documentation in an isolated environment and non-production credentials: identify package/version, install, configure auth safely, initialize client, make a basic request, handle errors/retries, complete a use case, find limits/pagination/webhooks, and upgrade from an older version.

Record agent/model, IDE or coding-agent surface, exact task/instructions, docs consulted, commands/code, build/test/runtime result, deprecated or incorrect calls, and reproducible failure point. Plausible generated code is not proof. Execute and verify it against authoritative package/API sources. Never expose secrets in prompts or logs.

## Workflow G — Referral and conversion attribution

Keep AI referral measurement separate from answer visibility. Where authorized, analyze GA4/PostHog or equivalent for AI-referred sessions, landing pages, engagement, signups/leads/demos/purchases, conversion rate, and revenue. Explain missing or unattributed referrals. Do not infer AI-driven conversions from direct-traffic growth alone. Connect proposed fixes to measurable outcomes and baselines where possible.

## Workflow H — Prioritization and verification

Prioritize transparently using buyer intent, commercial relevance, frequency, competitive disadvantage, misinformation severity, affected-page reach, correction effort/cost, and evidence confidence.

- **P0:** harmful misinformation, security exposure, critical canonical/indexing breakage, materially wrong pricing.
- **P1:** high-intent prompts where competitors are recommended and the business is absent; broken critical docs/setup.
- **P2:** content gaps, weak citations, stale comparisons, internal-link improvements.
- **P3:** low-volume exploratory opportunities.

Each action needs an owner, affected URLs, evidence, acceptance criteria, and verification steps. Do not report shipped unless repository/deployment evidence confirms it. Rerun the original prompt/task under comparable conditions after fixes and record before/after results.

## Suggested data model

Use durable queryable storage as volume grows: businesses, products, competitors, personas, markets, prompts, prompt_runs, answers, answer_mentions, citations, citation_domains, brand_facts, technical_audits, agent_tasks, agent_task_runs, referral_metrics, issues, experiments.

Every observation needs timestamp, source, method, scope, and provenance. Preserve raw observations separately from derived metrics.

## Reporting contract

Every report includes:
1. Coverage/freshness: platforms, surfaces, countries, prompt count, successful tests, failures, snapshot timestamp.
2. Executive summary and material changes.
3. Visibility metrics with denominators and sample sizes.
4. Unbranded discovery gaps and competitor wins.
5. Brand accuracy and misinformation.
6. Citation domains, URLs, and recurring patterns.
7. Technical readiness with exact URLs and verified findings.
8. Agent readiness when applicable.
9. Referral/conversion outcomes where measurable.
10. P0–P3 actions with owner, evidence, acceptance criteria, and due date.
11. Limitations, missing platforms, API-only testing, sampling bias, inaccessible sources, and hypotheses.

Use these labels consistently:
- **Measured:** directly observed.
- **Derived:** calculated from observations with formula.
- **Hypothesis:** plausible explanation requiring validation.
- **Recommendation:** proposed action, not a completed result.

## Cadence

For a lean programme:
- Weekly: rerun stable core prompts; review visibility, accuracy, citations, new customer questions, and discovered competitors.
- Monthly: refresh prompt coverage, competitor set, third-party profiles, and citation-domain analysis.
- On significant releases: rerun relevant docs and agent tasks.
- After each material fix: rerun the original affected prompts/tests.

Increase frequency only when volatility, commercial importance, and budget justify it.

## Tooling and cost discipline

Prefer existing MAXIMO infrastructure and genuinely free, permitted sources. Use paid APIs/crawlers only when a defined question cannot be answered adequately otherwise. If consumer-app access, geographic testing, API credentials, server logs, or analytics connectors are unavailable, mark that scope **untested** and state what access is required.

## Definition of done

An AEO work item is complete only when the original observation and conditions are stored; the issue is evidence-backed; the fix is reviewed and shipped or clearly pending; acceptance tests pass; the original prompt/task is rerun comparably; and before/after results plus limitations are recorded.

# Qualitative Content Analysis Protocol

**Working title:** Multilingual Visibility of Indonesian UNESCO World Heritage Sites on Wikipedia

**Version:** 1.0 (25 December 2026). This protocol is defined before the complete snapshot corpus is inspected. Any later changes must be recorded in the audit log.

## 1. Corpus and unit of analysis

The population comprises all ten properties in Indonesia inscribed on UNESCO's World Heritage List. The UNESCO property ID is the census key; Wikidata property P757 and the manually adjudicated primary entity determine exact article identity. Search terms or a similarly named component are not interchangeable with the inscribed property. In particular, Borobudur and Prambanan individual temples are not automatically substituted for the serial temple compounds. Ombilin Coal Mine is linked to UNESCO ID 1610 but its article scope is inspected for whether it covers the wider mining-heritage designation or primarily one mine. Such scope limitations are flagged rather than concealed.

The textual analytical scope is restricted to Indonesian and English editions of Wikipedia, justified as a national-language and internationally accessible-language contrast. It is not a sample of all multilingual readers and does not imply readers' nationality. The quantitative language-visibility inventory has a wider scope; its findings must not be projected onto the two-language content corpus.

The cutoff is 2025-12-31 23:59:59 UTC. The latest surviving revision at or before the cutoff is retrieved by MediaWiki's public revisions API. Current sitelinks are retrieved in December 2026. A currently absent sitelink is evidence only of absence in the *current exact-entity inventory*; it is not proof of absence at every date in 2024–2025. An existing current page with no accessible historical revision or a historical redirect is distinct from a successful article retrieval. No alternate article will be substituted solely to fill a cell. Historical title moves are tracked as known direct-title log events, not treated as a complete title chain. The earliest surviving revision is informative but may not establish the original creation date or uninterrupted article identity.

Article narrative is the coding scope. The script preserves headings and text paragraphs while excluding infobox, templates, references/citations, categories, gallery, external link and bibliography sections. A narrative fragment must have at least four whitespace-delimited tokens. Images, infobox-only entries, references and talk pages are not interpreted as narrative text. Whitespace token counts are descriptive corpus-size indicators, not linguistically equivalent word counts across languages. Raw historical Wikitext is retained for revision provenance, not for publishing copyrighted excerpts without license compliance.

The article edition is the primary content-analysis unit. Sections and paragraph fragments are evidence locators. A code is present (1) if at least one substantive qualifying statement exists in eligible body narrative. Zero (0) means no qualifying statement found within the reviewed narrative of an otherwise eligible historical article edition; it does not indicate real-world absence. Unavailable, mismatched, redirect, insufficient or unassessed text receives blank/NA, never 0. Multiple codes may apply to the same paragraph. Code presence is not claim endorsement and does not establish fact accuracy.

## 2. Codebook (binary presence)

| Code | Construct | Include | Exclude |
|---|---|---|---|
| H01 | Historical development | Explicit chronology, origin, archaeological discovery, establishment, construction, historic development or significant historical change of the property | An isolated UNESCO inscription date, present-day location alone, timeless description |
| H02 | Heritage significance and values | Substantive explanation of cultural symbolism, archaeological/paleontological importance, natural/ecological or landscape significance, associated traditions, or statement explaining outstanding universal value/designation criteria | An isolated UNESCO label/date with no explanation; generic praise and location |
| C01 | Conservation problems and threats | Explicit losses, risks, threats, pressures, degradation, illegal exploitation or vulnerabilities affecting heritage resources | Generic mention of preservation without specifying problem; hazards outside the property |
| C02 | Conservation and preservation response | Explicit protection, preservation, restoration, monitoring, rehabilitation, legal protection, conservation measures or conservation management activity | Bare use of the words national park/World Heritage Site without evidence of response or activity |
| T01 | Visitor-facing interpretation and experience | Tourism/recreational visitation, specific visitor activities, exhibitions, museums, interpretive facilities and services, visitation regulations or explicitly tourism-oriented resources | General scenery, biodiversity or cultural significance without visitor-facing framing |
| T02 | Visitor access and practical travel information | Practical transport route, visitor access route, ticket/fee, visitor opening or visiting time, capacity/access rules, or specific navigational logistics | Administrative location, geographic distances without practical access context |
| G01 | Local communities and living practices | Explicit local people, community participation, livelihoods, customary practices, community relationships with the site or ongoing cultural/social practices | Mere administrative place names or isolated ethnic name without statement of activity/relationship |
| G02 | Institutional governance and policy | Named authority, institution, management actor, legal process, formal governance, designation procedure, jurisdictional responsibility or policy decision affecting the property | UNESCO listing year alone with no procedural/responsibility information; generic administration |

## 3. Evidence and audit

Each eligible article is read in entirety (cleaned narrative plus raw text where cleaning creates ambiguity). Coding uses explicit meaning rather than raw counts or word spotting. For each positive code, retain the permanent revision URL, section/paragraph ID, and brief analytic paraphrase of qualifying content. The evidence register reports short excerpts only when necessary, with attribution and revision permalink. No author/editor personal identities are collected. Record article-scope concerns, ambiguities and exclusions. Review every zero for same-language evidence before reporting. The primary comparative results use site-wise matched pairs where both 2025 snapshots have comparable scope. Unpaired entries inform coverage/context but are not mixed into paired language differences. Report absolute counts, eligible denominators and exact paired patterns; avoid population-level inference, causality and significance claims with small N.

The coding is AI-assisted retrieval and analytic coding. There is no independent human second coder, no reported inter-coder reliability or claims of independently human-verified interpretive agreement. Any human confirmation or changes must be documented; the manuscript must say so truthfully. An automated second pass is only an internal consistency check, not inter-coder reliability. Human review is recommended before submission.

All content-derived claims concern *representation in the archived articles*, not the site's true conditions, visitor numbers, author intent, quality or completeness in other information platforms. The website can publish derived indicators and licensed short evidence with source links, not entire copyrighted or attribution-free source content.

## 4. Source documentation

- UNESCO Indonesia, official census: https://whc.unesco.org/en/statesparties/id
- Wikidata property P757: https://www.wikidata.org/wiki/Property:P757
- MediaWiki revisions API: https://www.mediawiki.org/wiki/API:Revisions
- MediaWiki move log API: https://www.mediawiki.org/wiki/API:Logevents
- Wikipedia licensing overview: https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use
- Content software: Python 3, requests, mwparserfromhell 0.7.2; snapshot cutoff in UTC and no author names extracted.


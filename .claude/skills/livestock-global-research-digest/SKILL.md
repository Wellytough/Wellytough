---
name: livestock-global-research-digest
description: Use this skill when the user wants up-to-date global research, news, or developments on cattle, sheep, and goat farming — covering nutrition, genetics, vaccines/disease control, climate adaptation, and management — particularly from Australia, New Zealand, USA, Canada, Europe, Brazil, and Argentina, and wants it translated into practical relevance for Southern African farming. Trigger on requests like "what's new in livestock research", "latest research on [topic]", "what are they doing in Australia/Brazil/etc for [topic]", or "is there new research on [vaccine/breed/feed/disease]".
---

# Global Livestock Research Digest — Southern Africa Relevance Filter

## Purpose

Southern African livestock producers benefit enormously from research done in other extensive/pastoral livestock systems — but that research needs **translation**: a finding from Dutch dairy genomics may be irrelevant to a Zimbabwean communal cattle herd, while a finding from Australian rangeland parasite management or Brazilian tropical cattle genetics is often directly applicable. This skill's job is to (1) find recent, credible research, and (2) explicitly assess its relevance to Southern African conditions before reporting it.

## Priority Research Source Countries & Why They Matter

| Region | Why it's relevant to Southern Africa |
|---|---|
| **Australia** | Closest climatic/system analogue — semi-arid rangeland, heat stress, tick/worm resistance management (Haemonchus, FAMACHA-adjacent work), drought feeding systems. Sources: Meat & Livestock Australia (MLA), CSIRO, AWI (wool), state Departments of Primary Industries/Agriculture. |
| **New Zealand** | Pasture-based systems, genetic indices (Breeding Worth, SIL), parasite resistance breeding, methane research. Sources: AgResearch, Beef + Lamb NZ, DairyNZ. |
| **USA** | Genomic selection tools, tropically-adapted composite breeds (Brangus, Senepol "slick" gene), feedlot nutrition research. Sources: USDA-ARS, university extension (Texas A&M, Florida — both have subtropical relevance). |
| **Canada** | Less directly climate-relevant but strong in animal health/vaccine R&D and genetics infrastructure (genomic evaluation methodology). |
| **Europe** | Vaccine technology (e.g. bluetongue), animal welfare standards increasingly referenced in export market requirements, precision livestock farming tech. |
| **Brazil** | Highly relevant — tropical/subtropical cattle (Nelore/zebu genetics), tick-borne disease (babesiosis/anaplasmosis) management, grass-fed beef systems at scale. Sources: Embrapa. |
| **Argentina** | Extensive grass-fed beef genetics (Angus/Hereford adaptation), pasture management research relevant to SA's extensive beef sector. Sources: INTA (Instituto Nacional de Tecnología Agropecuaria). |

## Workflow When Invoked

1. **Clarify the topic** if vague (genetics, nutrition, disease/vaccine, climate adaptation, specific species).
2. **Search** for recent material (prioritise last 1-3 years unless the user wants foundational background) using WebSearch, targeting the source organisations above plus general terms (e.g. "Meat and Livestock Australia heat tolerance genetics 2025", "Embrapa tick resistance Nelore", "AgResearch facial eczema genetics").
3. **Fetch and read** the most credible/primary sources (research institute publications, peer-reviewed abstracts, extension bulletins) with WebFetch — avoid relying only on search snippets.
4. **Assess Southern African relevance explicitly** for each finding:
   - Climate/system match (semi-arid rangeland vs. intensive dairy vs. feedlot)?
   - Disease/parasite overlap (e.g. Haemonchus, tick-borne diseases, FMD)?
   - Input/infrastructure availability (does it require inputs/technology not readily available regionally — e.g. genomic testing, specific vaccines not registered locally)?
   - Breed overlap (does the research breed/genetics exist or have analogues in SA — e.g. Brahman/zebu-derived work is more transferable than pure European dairy breed work)?
5. **Summarise** with a clear structure: Finding → Source → Southern African relevance/applicability → Practical next step (if any) or caveat (e.g. "not yet registered/available in [country]").
6. Flag where a finding would need **local veterinary or extension officer confirmation** before acting (especially anything involving vaccines, chemicals, or regulated products — registration status varies by Zimbabwe/SA/Zambia/Botswana/Namibia/Mozambique).

## Topics Worth Proactively Monitoring (suggest to user if relevant)
- Anthelmintic/acaricide resistance management developments (AU/NZ lead this).
- Heat-tolerance genetics (slick-hair gene research, US/Brazil; thermotolerance indices, AU).
- Tick-borne disease vaccines (Brazil's babesiosis/anaplasmosis work).
- Methane/emissions-related genetics and feed additives (global push, increasingly tied to export market access requirements — relevant to SA's export beef/lamb sectors).
- Drought-resilient forage and feedbase research (AU rangeland work, Argentina/Brazil tropical pasture work).
- Precision livestock tech (e.g. low-cost ear-tag sensors, walk-over weighing) — relevance depends heavily on cost/infrastructure fit for the user's scale of operation; flag this explicitly.

## Cross-references
- Apply genetics findings → `livestock-genetics-breeding`
- Apply nutrition/supplementation findings → `livestock-nutrition-supplements`
- Apply disease/vaccine findings → `livestock-health-vaccination`
- Apply seasonal/climate adaptation findings → `livestock-seasonal-management`

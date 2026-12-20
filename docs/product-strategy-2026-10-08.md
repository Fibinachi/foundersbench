# Founders Bench: Product Strategy
Draft 2026-10-08. From the Oct 8 interrogation and Room sessions.

## The thesis

The method is: documents in, mind out. Enough letters, speeches, and writings, and you can reconstruct how someone thought, not just what they said: their vocabulary, their moves, their evasions, the places where their principles broke. I can basically build a homunculus of any one I want if they have enough documents. The Founders are just the first application.

Corpus depth is the quality metric. Every figure gets a corpus score, shown honestly in the UI. Deep corpus, deep mind. Thin corpus, thin mind, labeled as such. The threshold question is empirical: how many documents before the homunculus is faithful rather than plausible.

## Two editions, one engine

### Legal Edition
Buyer: firms, judges, clerks, originalist scholars, appellate litigators. Job: original-public-meaning research.
Interaction: brief the bench on a constitutional question; get sourced analysis from each founder's corpus.
Non-negotiables: every claim cited to a specific document, date, recipient. Corpus transparency (which edition, what is included, what is missing). No dramatic inference: the persona reasons only from retrieved sources. Honest empty: "no letter on this subject in the corpus." Era benches: founding (first 10 amendments), Reconstruction (13th/14th/15th).
Pricing: professional SaaS, $200-500/month per seat. A Westlaw add-on, not a consumer app.
Moat: the corpus plus the citation discipline. A lawyer needs to cite the output. If the citation is real, it is billable. If it is vibes, it is malpractice-adjacent.

### Educational Edition
Buyer: schools, districts, museums (sequencing below). Job: teach students to think historically through confrontation.
Interaction: the Room. Socratic dialogue, multi-figure confrontation, teacher-directed scenarios. Plus the Witness: first-person testimony, no argument.
Non-negotiables: same corpus, same citations, but the mode permits reasoned extrapolation (labeled). Teacher dashboard: suggested pairings, scenario builder, standards mapping. Guardrails that are age-appropriate without sanitizing. Efficacy metrics: pre/post reasoning assessments.
Pricing: per-student institutional, $5-15/student/year. District licenses.
Moat: the confrontation engine plus the surrender behavior. Nobody else has founders who lose arguments.

### The split, and the sequencing
One engine, two strictness settings. Legal runs at maximum evidentiary rigor. Edu permits the persona to reason beyond the sources when labeled, because the pedagogical value is in the reasoning, not just the retrieval.
Build the engine once, ship Legal first: the buyer is clearer, willingness to pay is higher, and the citation discipline it forces is the infrastructure Edu needs. Edu is a mode, not a second product.
Risks of splitting too early: pre-launch on both. Do not build two products before either has a user.

## Modes

### 1. Brief the Bench
Student or lawyer briefs a founder on a question; the founder responds from documented principles with citations. Baseline mode for both editions.

### 2. The Room (Edu)
Two figures in confrontation: Toussaint interrogating Jefferson, Malcolm prosecuting Davis, Anarcha facing Sims, Smith debating Marx. The collision of moral frameworks, live. The persona's superpower is losing: Jefferson conceding Haiti, Davis confessing to Mandela. That behavior must be engineered, not emergent. Pairing intelligence required: the system recommends the confrontation, not just the stage.

### 3. The Witness (Edu)
Testimony, not argument. The student listens. Seed corpus: the WPA Slave Narratives (2,300+ interviews, Library of Congress, fully digitized) plus published narratives (Jacobs, Northup, Douglass). The Holocaust-education parallel is exact: first-person victim narrative transforms attitudes where textbooks inform. The pedagogical arc for a Founding-and-slavery unit: brief the Founder (Jefferson) -> enter the Room (Jefferson vs. Douglass) -> hear the Witness (WPA narrative). Principle, confrontation, human cost.

## The corpus architecture

No pre-translation. The pipeline:
1. Digitize (OCR of French archival material -> clean text).
2. Ingest (French documents into the corpus, tagged lang: fr).
3. Retrieve (semantic search works cross-lingually: an English query matches French documents).
4. Generate (model reads French sources, responds in the user's language).
5. Cite (French original plus model-provided translation, clearly labeled).

One corpus, not two. Translation quality improves with the model, not with the budget. The French original stays authoritative for scholars. Same pipeline handles Spanish, Haitian Creole, whatever the archives hold. This is the internationalization architecture, not a Toussaint special case.

## The Toussaint problem (archival inequality)

The figure who most needs to be heard has the thinnest digitized corpus, precisely because of the systems he fought. The enslaver got a secretarial staff and a published edition. The liberator got scattered boxes in Aix. The thinness is itself a teachable fact, labeled in the UI.

Corpus reality:
- Direct writings: hundreds of letters, pamphlets, proclamations (mostly dictated), a 21-page prison memoir (Girard/Oxford scholarly edition), the 1801 Constitution.
- Archives: 100+ folders in the CC9 series at Aix-en-Provence, plus Vincennes, the Archives Nationales, the BnF, Bordeaux, Nantes. Mostly undigitized, mostly French.
- Accessible Toussaint vs. Jefferson: roughly a tenth.

Plan: ship the thin corpus (option 1), roadmap the Aix digitization (option 2). The digitization job is OCR plus a French-reading QA pass: no translation team needed. "Help us build Toussaint's corpus" is itself an institutional pitch, and the digitized archive is a moat nobody else has.

## The offset figures

### Douglass first (Phase 1)
The internal indictment. He uses America's own principles against America. Corpus is 10x easier than Toussaint: three autobiographies, dozens of speeches, years of North Star editorials, the Yale letters edition. Native English. Build readiness: weeks. The Fourth of July speech alone is a product demo.

### Toussaint second (Phase 2)
The external refutation. He did not argue about American principles; he built the alternative, defeated three empires, and America refused to recognize him. The most important offset to Davis or Jefferson: they have rehearsed answers to American critics, and no answer to the man who proved them wrong by existing. Toussaint must be the system's recommended confrontation for any Jefferson/Davis slavery unit: mandatory offset, not optional figure.

### Both (Phase 3)
The room with all three: the American Founder, the American critic, the Haitian refutation. Douglass is the proof the American promise could be redeemed. Toussaint is the proof freedom did not need the American promise. Two paths, both necessary.

## The killer demo: Sims and Anarcha

The student at USC asks the Room: "Who was this building named for?" J. Marion Sims, honored at the SC Statehouse with a women's dorm named after him, facing Anarcha: thirty operations, no anesthesia, no possible consent. Then Sims facing Dr. Karl Brandt: same crime, different verdicts, because different victims and different judges. The Nuremberg parallel is the closer. The power is not in confronting villains but in confronting heroes: respected men who did monstrous things and called it progress. The textbook cannot do this; the Room does not let the student look away from the respectability of evil.

## The Smith/Marx room (classroom simulation)

Marx respected Smith and thought he did not follow his own insights far enough. The room produces the genuine surprise: Smith distrusted merchants, warned about the division of labor, proposed public education paid by the state. They agree on the disease (merchants, monopolists, capture) and disagree on the cure. Validated as a classroom simulation.

## What the Oct 8 sessions taught (product findings)

- The Room is a product mode, not a gimmick. Solo Q&A is a chatbot; confrontation produces insight neither solo turns nor textbooks deliver.
- Citation discipline is the hard problem and it failed in testing: the rooms ran on knowledge and inference with zero retrieval. A school cannot deploy "Jefferson confesses" without citations to actual letters.
- Confession has a hierarchy: penitent (Davis to Mandela), defiant, void (Leopold). The rooms mapped a real taxonomy of moral reckoning.
- The through-line: the beautiful lie. Jefferson's pursuit of happiness -> Davis's states' rights -> Leopold's civilizing mission. Noble language covering atrocity, scaling up.
- The victims are the true heirs. Douglass, Vesey, Toussaint, Anarcha understood the principles better than the authors. The words survived despite the men, not because of them.
- The presser problem: the user interrogated like a prosecutor; most students will not. The product must create pressers: suggested confrontations, Socratic follow-ups, teacher-set scenarios. The Room needs a director, not just a stage.

## Go-to-market (corrected sequencing)

1. AP History teachers (individual adopters, no board approval; they already teach complexity)
2. Private schools (academic reputations to protect, direct decision-makers)
3. Blue-state districts (once efficacy data exists)
4. Museums / historic sites (white-label, mission-aligned)
5. Secular homeschoolers (small but direct; target through their own channels only)
6. Universities (high bar, slow)
7. Red-state districts (last; only with the "serious enough to interrogate" framing)
8. Conservative homeschoolers: never. Do not spend a dollar here.

The pitch: sell the method (Socratic, sourced, rigorous), let the content emerge from the sources. "We take the Founders seriously enough to interrogate them." When challenged: "We are quoting his letters. Which letter would you like us to remove?" The student discovers the contradiction; the product never teaches a conclusion.

Vocabulary discipline: primary-source reasoning, Socratic dialogue, multiple perspectives, intellectual rigor, student-led inquiry. Never: decolonizing history, critical interrogation, dismantling myths, reckoning with the past, teaching the truth about.

The standards shield: map every unit to state standards. "Analyze primary sources," "evaluate multiple perspectives," "construct arguments from evidence." When a parent complains, the teacher cites the standard. That ends the conversation in most districts.

## Development timeline (estimated 2026-10-08)

Legal Edition MVP: 4-6 weeks. Mid-November 2026.
- Citation hardening (per-turn enforcement, fail-loud): 1-2 wks. Highest-risk item; the product lives or dies here.
- Poll-leader gating (1 founder live, 3 coming soon): 2-3 days.
- Corpus audit (OCR, dates, dedup, author filtering): 1-2 wks. Hamilton/Madison Federalist overlap needs fixing.
- Real API testing (Anthropic + OpenAI): 1 wk, adversarial citation prompts included.
- Packaged executables (Win/Mac): 1 wk. Can drop for web-first v1.

Educational Edition pilot: 8-12 weeks after Legal ships. March-April 2027.
- Room mode (multi-figure orchestration): 2-3 wks.
- Teacher dashboard (pairings, scenarios): 2-3 wks. Needs a real teacher partner now.
- Douglass corpus: 1-2 wks.
- Toussaint thin corpus: 1-2 wks (published collections only; Aix digitization is the longer roadmap).
- Witness mode (WPA narratives): 2 wks. Easier than the Room: retrieval plus narrative, no orchestration.
- Standards mapping: 1-2 wks.
- Guardrails (age-appropriate, no sanitization): 1 wk. Design problem, not just filters.
- Multilingual pipeline (French OCR -> model translation): 2-3 wks. Parallelizable with Room mode.

Compressors: poll winner picked Monday (unblocks gating); a teacher partner now (dashboard built to a real user); web-first for Legal v1.
Killers: corpus licensing review (Gutenberg redistribution terms, unresolved); citation hardening harder than estimated; competing priorities pulling build time.

## Milestones (for the tracked goal)

1. Legal MVP: citation hardening done, corpus audit done, APIs tested, poll-leader gating live. Ship criterion: a lawyer can brief the bench, get cited answers, verify every citation.
2. Legal launch: teaser posted (2026-10-09), executables/web build, first external user.
3. Edu pilot spec: written with teacher partner; Toussaint flagged as mandatory offset; Douglass corpus scoped.
4. Edu pilot: one classroom, one unit (Founding and slavery), three modes (Brief, Room, Witness), teacher can run a Room session.
5. Efficacy claim: pre/post reasoning assessments prove students think harder after the confrontation than after the textbook.

## Open questions

- Which founder wins the poll Monday (unblocks gating).
- Teacher partner for the dashboard: identified or not yet.
- Aix digitization: partnership vs. solo archival trip; costed or not yet.
- Figure-selection policy for the Room: editorial judgment required for dangerous figures (the "both sides" trap: no confrontation mode for Holocaust deniers). Written down before Edu pilot.

# MedPrep — Project Document (Live, Repo-Tracked)
*This file lives in the repo at `PROJECT_DOC.md` and is the single source of truth for the project. Claude updates it directly after every significant change — new content, format corrections, roadmap shifts. Do not maintain a separate local copy; always pull the current version from the repo at the start of a session.*

*Last updated: July 2026 (design system corrected to match live dark theme; ECGWave hero component documented)*

---

## 0. READ FIRST — Current Status & How We Work (updated Dec 2026)

**Bank now:** 910 questions, 8 subjects, 77 subtopics (Anatomy 145, Physiology 121, Forensic Medicine 116, Pathology 110, Pharmacology 110, Microbiology 110, Biochemistry 110, Community Medicine 88). Sections 7-9 below describe older states; the Dec 2026 sections at the end of this file are the newest. Newest standards: 5 options for all NEW questions, exactly 3-sentence explanations everywhere, cognitive-level ratios in Section 6a.

**Where the latest rules live:** 5-option rule (Section 6a), Autopilot batch procedure (Section 10a), Year 1 coverage plan and Anatomy gap-fill (near the end), Marketing and content plan (Section 12). Do not ask the founder to re-explain these; follow them.

**THIS REPOSITORY IS PUBLIC (checked Dec 2026): anyone can read this file and `data/questions.json`. Never put personal details, finances, business strategy, tokens or anything private here; keep those in the chat and project memory only. If paid content is ever planned, consider making the repository private first (Vercel can deploy private repositories).**

**STANDING RULE — KEEP THIS FILE CURRENT:** Whenever a new point, decision, rule, preference, plan or lesson is made or discussed in a session (even a small one), write it into this file in that same session, in the right section, and push it. Do this without being asked. Do not wait for the end of the session. If no GitHub token is available in that session, say so plainly, list the pending doc updates in the reply, and push them as soon as a token is pasted. Before ending any session, check: "did we decide anything that is not yet in this file?"

**Working style of the founder:** short messages; prefers a clear recommendation with reasoning, then decides; when he says "decide yourself / just do it", act without further questions and report briefly afterwards. Wants honest limits, not overclaiming. Pastes a fresh GitHub PAT each session; never store it, delete it from the sandbox when done and remind him to revoke it.

---

## 1. What is MedPrep?

MedPrep is a medical MCQ practice web app for medical students. It tests **basic factual and conceptual knowledge the way a real university subject exam does** — not clinical reasoning, not licensing-exam-style integrated vignettes.

**Origin story (why this matters):** The founder is a medical graduate who, as a student, found that existing practice resources were already too clinical-vignette-heavy — full staged patient cases when what he actually wanted was a tool for plain factual recall practice ahead of college papers. MedPrep exists to fill that specific gap: a clean, subject-wise question bank that mirrors what a real 1st/2nd-year university exam paper looks like, with textbook-referenced explanations.

**Live app:** https://medprep-three.vercel.app
**Repo:** `manast23/medprep` (private, GitHub)

---

## 2. Positioning

General medical knowledge practice app — not tied to any specific exam, country, or university. Nothing inside the app mentions a specific exam or audience. Exam-specific targeting (NRE, PMDC, foreign graduates) is reserved for social media marketing only.

**NRE 2023 syllabus and First Aid are reference tools for TOPIC SELECTION ONLY** (what subtopics to cover) — never for question format or difficulty. This distinction was a major correction made in July 2026 (see Section 6).

---

## 3. Tech Stack & Design System

| Layer | Tool |
|---|---|
| Framework | Next.js |
| Hosting | Vercel (auto-deploy on push to main) |
| Repo | GitHub — `manast23/medprep` (private) |
| Styling | CSS Modules |
| Content | `data/questions.json` |
| Database | None yet — JSON file only |
| Auth | None yet |

**Aesthetic (corrected July 2026 — the table below was stale/inaccurate):** Dark, clean, modern. Green-tinted dark background (`#022c22`), radial gradient from `#064e3b` (top) through `#022c22` to near-black `#0b0f10`.

| Token | Value |
|---|---|
| Background | `#022c22` |
| Primary green | `#10b981` |
| Primary dark green | `#065f46` |
| Accent (soft mint) | `#95d3ba` |
| Border radius | `12px` |

**Pages:** Home (`/`, subject selection + settings sidebar) → Quiz (`/quiz`, question + options + progress bar + explanation panel) → Results (`/results`, score + topic breakdown).

**Hero/background component — `ECGWave`:** Replaces the old `StarField` dot-grid component (deleted; was used in both the hero and subjects section). Renders an animated ECG waveform:
- Path: exact reference waveform (P-wave curve → sharp QRS spike → T-wave curve, repeated 4x) on a `viewBox="0 0 1600 450"` canvas.
- **Layered glow technique:** 7 stacked `<use>` copies of the same path at increasing stroke-width (5→26) and decreasing opacity (0.90→0.08), each through a shared `feGaussianBlur` (`stdDeviation=16`) + `feMerge` filter, topped by a crisp bright-edge layer (`#DCEFFF`, width 3.8) and an "electrical energy core" layer using a 10-stop blue→white→coral→orange gradient (`#DCEFFF` → `#F15E4E`), width 2.
- **Reveal mechanism:** not a dash-based comet — a soft gradient-fade `<rect>` (black→gray→white across its width) inside an SVG `<mask>`, animated left-to-right via SMIL `<animate>` on its `x` attribute (`-260` → `1600`, `dur=16s`, `repeatCount=indefinite`). Only the portion of the wave currently under the moving band is visible, giving a natural traveling-glow sweep with built-in fade in/out at the edges.
- **Per-instance unique IDs:** since the component renders twice on the page (hero + subjects section), all SVG ids (`path`, gradients, filter, mask) are suffixed with a React `useId()`-derived value to prevent cross-instance collisions.
- **Reduced motion:** JS-based `matchMedia('(prefers-reduced-motion: reduce)')` check (not CSS — SMIL `<animate>` can't be paused via CSS `animation-play-state`); renders nothing when the user prefers reduced motion.
- Files: `components/ECGWave.js`, `components/ECGWave.module.css` (layout only now — all animation/color lives inline in the SVG).

**Subject card images:** `public/[subject].jpg`, 429×240px. Must be built before writing questions for any new subject.

---

## 4. Question Schema

**Data file:** all questions live in ONE file, `data/questions.json` (about 1.15 MB, 910 questions as of Dec 2026, pretty-printed with 2-space indent). It is imported at build time by `pages/index.js` and `pages/quiz.js`; there are no other data files. The app ignores unknown fields, and the results page groups by `subtopic || topic || subject`, so extra or missing optional fields are safe. Legacy optional field `topic` exists on only 170 older questions; do not add it to new questions.

```json
{
  "id": 617,
  "subject": "Community Medicine",
  "subtopic": "Epidemiology",
  "type": "factual",
  "question": "...",
  "options": ["A", "B", "C", "D", "E"],
  "correct": 2,
  "explanation": "Sentence 1. Sentence 2. Sentence 3.",
  "reference": "Book title, edition — Chapter",
  "reference_url": "https://...",
  "cognitive_level": "recall",
  "concept": "short-kebab-case-concept-id"
}
```

**Field rules:**
- `id` — sequential integer, never reused
- `type` — `factual` or `clinical`. **`clinical` is only valid for Anatomy, Physiology, and Biochemistry.** Pathology, Pharmacology, and Microbiology use `factual` exclusively (see Section 6).
- `correct` — zero-indexed (0=A ... 4=E)
- `reference` — book + edition + chapter only, no page numbers
- `reference_url` — StatPearls, NCBI Bookshelf, MSD Manual, or Radiopaedia only. Every URL must be verified live (HTTP fetch or explicit search confirmation) before inclusion — do not guess NBK IDs.
- `cognitive_level` — `recall`, `understanding`, or `applying` (see Section 6a). **New field, added July 2026.** Not yet backfilled on the existing 694 questions — see Section 9 roadmap.
- `concept` — short kebab-case id of the single syllabus concept the question tests (e.g. `erbs-palsy-roots`). **Required on every NEW question from Dec 2026** (founder approved). Sibling questions that test the same concept from different angles share the same id, and different concepts never share one. Older questions are untagged (optional backfill later); the quiz does not use the field yet (one-question-per-concept sampling is deferred app work).

---

## 6. Question Writing Standard (CORRECTED July 2026 — READ THIS BEFORE WRITING ANY QUESTION)

**This supersedes all prior guidance.** The original question-writing rule ("Always use a clinical scenario, never a bare fact," with a full staged patient case as the template) was wrong and produced ~394 over-staged questions across the bank that read like licensing/board-exam vignettes (USMLE/NRE-style) rather than university subject papers. That rule is retired.

**The actual standard, by subject group:**

### Pre-clinical, foundational subjects: Anatomy, Physiology, Biochemistry
Overwhelmingly direct factual/mechanism/identification questions. A "clinical" question here should be at most a **brief one-line trigger** (e.g. "infant with musty urine odor" for PKU, "wrist drop after humeral fracture" for radial nerve) — never a staged case with age/sex/vitals/labs/multi-step reasoning. `type: "clinical"` is retained for these subjects for that narrow use.

### Para-clinical, basic medical science subjects: Pathology, Pharmacology, Microbiology
**Policy correction (July 2026):** These three subjects are internationally classified as basic/para-clinical medical sciences, taught and examined *before* students begin clinical rotations. Real university papers for these subjects (verified against actual PMDC/NUMS-aligned MBBS pharmacology and pathology MCQ banks) do not stage patient encounters at all — they ask the disease/drug/organism fact directly:
- "Kernicterus is an adverse effect of which drug class?"
- "Which organism most commonly causes bacterial pharyngitis (sore throat)?"
- "Stevens-Johnson syndrome is an associated adverse effect of which drug class?"
- "Which topoisomerase do fluoroquinolones inhibit in Gram-negative bacteria?"

**`type: "clinical"` is retired entirely for Pathology, Pharmacology, and Microbiology. Every question in these three subjects is `type: "factual"`.** No patient is invoked at all — no age, no sex, no "presents with," no symptom timeline, no vitals, no lab panel dressed up as a case. The disease/drug/organism correlate itself (which is the actual exam-relevant fact — e.g. which organism causes X, which drug causes Y, which drug treats Z) is asked directly as a fact, not narrated through a fictional patient. This is a stricter standard than the original July 2026 correction applied to these subjects (which still allowed a "short clinical stem, one detail") — the further correction is: even that one-detail stem should usually be dropped in favor of a direct fact statement, unless the fact genuinely cannot be phrased without a causal trigger (e.g. an interaction that only manifests in a specific context).

### General rules (all subjects)
- **No cross-subject dressing.** Don't borrow content from another subject to add clinical flavor (e.g. no CML/Philadelphia chromosome in a Biochemistry question — that's Hematopathology).
- **No content duplication** — check nearby questions in the same subtopic before finalizing a batch; don't test the identical fact twice under different wrapping.
- Target average stem length: roughly 10–20 words for para-clinical subjects (direct fact statements are naturally short), 15–25 words for pre-clinical subjects with a one-line trigger. Anything pushing 30+ words with embedded vitals/labs is a signal it's drifted toward board-exam style.

**Explanation format (unchanged):** exactly 3 sentences — (1) why the correct answer is right, (2) a reinforcing mechanism/detail, (3) why the main distractor is wrong.

---

## 6a. Cognitive-Level Framework & Item-Writing QA Checklist (Added July 2026)

**Basis:** Cross-referenced against the NBME Item-Writing Guide (6th ed.), the University of Toronto MD Program's "Essentials of Item-Writing" (Remembering/Understanding/Applying model, based on revised Bloom's taxonomy), and a synthesis of 14 international MCQ guidelines (Balaha, 2019, *Education in Medicine Journal*) covering NBME, RCPSC (Canada), Saudi Commission for Health Specialties, University of Dundee (UK), UWSOM, UT Austin, and others. Core item-quality rules are treated as universal (converged across all 14 sources regardless of country); only the target cognitive-level proportions are customized to MedPrep's factual/conceptual, non-licensing positioning.

**The three cognitive levels (apply within every subject, not just clinical ones):**
- **Recall** — pure fact retrieval, no scenario. E.g. "Which of the following muscles inserts on the coracoid process?"
- **Understanding** — mechanism/relationship/"why or how," still no patient scenario. E.g. "A lesion of the axillary nerve would most likely impair which of the following movements?"
- **Applying** — a genuine (brief, per Section 6) clinical trigger requiring the fact be used in context. E.g. "A patient with a winged scapula after axillary lymph node dissection most likely has injury to which nerve?"

**Target proportions per subject group** (deliberately lower on "Applying" than licensing/clinical-judgment exam benchmarks, consistent with MedPrep's factual/conceptual positioning):

| Subject group | Recall | Understanding | Applying |
|---|---|---|---|
| Pre-clinical (Anatomy, Physiology, Biochemistry) | 45–55% | 35–45% | 10–15% |
| Para-clinical (Pathology, Pharmacology, Microbiology) | 30–40% | 40–45% | 20–25% |
| Community Medicine / Forensic Medicine | 30–35% | 40–45% | 20–25% |

**Quiz-session behavior:** when a user starts a quiz, the session sampler should draw from each subject's tagged `cognitive_level` pools in the above proportions, not pure random draw. This requires (1) every question tagged with `cognitive_level`, and (2) quiz-session-building logic updated accordingly — see Section 9 roadmap; not yet implemented as of this update.

**20-point item-writing QA checklist** (consensus-frequency across 14 international guidelines shown in parentheses; treat ≥70% as hard QA gate, <70% as best-practice):

*Format:* single best answer (71%) · vertical option layout (36%) · sound grammar/spelling (64%) · clear simple vocabulary (64%) · avoid cueing/cross-referencing between items (71%)

*Content:* test important/significant material, not trivia (93%) · one objective per item (71%) · original material, not recycled test-bank (36%) · balance across cognitive levels (50%) · avoid tricky/misleading items (71%)

*Stem:* question or short vignette + lead-in, never a bare completion fragment (86%) · positive phrasing only, no EXCEPT/NOT (86%) · central idea lives in the stem, not the options (86%) · cover-the-options rule — answerable without seeing options (50%) · avoid absolute terms — never/always/usually/often (64%)

*Options:* plausible, homogeneous, parallel length (95%) · logical/alphabetical/numerical order, no overlap (82%) · avoid "all/none of the above" or compound options (81%) · avoid vague terms — frequently/rarely/commonly/may (79%) · avoid test-wise flaws — grammatical cues, word repetition ("clang clues"), convergence (79%)

**Additional flags to check during QA passes:**
- **"Too long to be wrong"** — don't let the correct option be conspicuously longer/more detailed than distractors.
- **Option-count standard (decided Dec 2026):** every NEW question has exactly 5 options (A–E). Existing questions keep their current option count — the ~336 older 4-option questions (Anatomy, Physiology, Pathology, part of Pharmacology) are deliberately NOT being backfilled. If a new fact can't support 4 plausible wrong answers, pick a different fact or angle rather than adding a filler distractor.
- **Negative-phrased items** (if ever unavoidable) capped at ~10% of any given test.

---

## 7. Current Question Bank State (verified live, July 2026)

**Total: 880 questions across ALL 8 subjects (800 original + 80 added in the expansion batch, IDs 801–880 — see "Question bank expansion" at the end of this document). QUESTION BANK COMPLETE.**

| Subject | Count | Status |
|---|---|---|
| Anatomy | 105 | ✅ Retroactive rewrite COMPLETE (105/105) — see Section 8 |
| Physiology | 111 | ✅ Retroactive rewrite COMPLETE (111/111) + subtopic naming cleanup done — see Section 8 |
| Pathology | 100 | ✅ Para-clinical rewrite COMPLETE (100/100, all `factual`) — see Section 8 |
| Pharmacology | 100 | ✅ Para-clinical rewrite COMPLETE (100/100, all `factual`) — see Section 8 |
| Microbiology | 100 | ✅ Para-clinical rewrite COMPLETE (100/100, all `factual`) — Phase 1 + Phase 2 done, see Section 8 |
| Biochemistry | 100 | ✅ Complete — fully rewritten to corrected standard (IDs 517–616) |
| Community Medicine | 78 / ~80 | ✅ COMPLETE — subject card done, all 8 subtopics complete: Biostatistics (10), Epidemiology & Research Methods (12), Demography & Population Health (10), Communicable Disease Epidemiology & Control (12), Non-Communicable Disease & Public Health (10), Health Planning & Primary Health Care (8), Nutrition & Reproductive Health (8), Disaster Management & Environmental Health (8) — see Section 8 |
| Forensic Medicine | 106 / 106 | ✅ COMPLETE — subject card done, all 16 subtopics complete matching NRE 2023 syllabus exactly (pages 24–28, verified July 2026). IDs 695–800. See Section 8 for full subtopic breakdown. |

**Subtopic breakdown (Biochemistry, most recently completed, fully corrected):**
Proteins & Enzymes (14), Lipids & Fatty Acids (11), Porphyrins & Haemoglobin (10), Vitamins/Minerals/Nutrition (12), Carbohydrate Metabolism (14), Lipid Metabolism (10), Protein & Amino Acid Metabolism (12), Biochemical Genetics & Molecular Biology (10), Endocrine & Fluid Biochemistry (7).

---

## 8. ACTIVE TASK: Retroactive Format Rewrite

**Why:** ~394 clinical-type questions across the bank (built under the old "always clinical scenario" rule) are staged like licensing-exam vignettes rather than university-paper questions. Fixing retroactively, worst-offender-first.

**Order:** Microbiology → Anatomy → Physiology → Pharmacology → Pathology

### Microbiology (100 total) — ✅ COMPLETE (Phase 1 + Phase 2)
| Subtopic | IDs | Status |
|---|---|---|
| General Microbiology & Bacteriology | 417–436 | ✅ Rewritten (Phase 1, old standard); Phase 2 reclassified 6 already-direct organism-fact questions as `factual` |
| Gram-positive Bacteria | 437–451 | ✅ Rewritten (Phase 1; fixed #444 miscategorization — was testing a viral cause of croup under a bacteria subtopic); Phase 2 reclassified 3 |
| Gram-negative Bacteria | 452–466 | ✅ Rewritten (Phase 1; fixed #457 — was duplicate of cholera toxin mechanism already tested in #434; replaced with chancroid/H. ducreyi); Phase 2 reclassified 4 |
| Mycobacteria & Atypical Organisms | 467–476 | ✅ Rewritten (Phase 1); Phase 2 reclassified 1 |
| Virology | 477–496 | ✅ Rewritten (Phase 1); Phase 2 reclassified 5 |
| Mycology & Parasitology | 497–506 | ✅ Rewritten (Phase 1); Phase 2 reclassified all 10 |
| Immunology | 507–516 | ✅ Rewritten (Phase 1); Phase 2 reclassified 8 |

**Microbiology progress: 100/100 rewritten, 100/100 `factual`. Phase 2 confirmed the Phase 1 "brief clinical trigger" stems were already impersonal, direct organism-fact statements (lab/microscopy findings or disease-category descriptions, no invented patient with age/timeline) — so Phase 2 was a `type` reclassification pass rather than a rewording pass. Subject fully complete under the new standard.**

**This closes out the full para-clinical policy correction: Pathology, Pharmacology, and Microbiology are all 100% `factual`, zero `clinical`-type questions remain in any para-clinical subject.**

### Community Medicine (~80 total planned) — 🔄 IN PROGRESS
New subject. Subject card image complete (see Section 9). Question writing follows the NRE 2023 syllabus (pages 21–23) for topic/subtopic selection, but content is kept universally applicable — Pakistan-specific health-system material (Section 1 of the syllabus: "Health Systems in Pakistan," district health system, national programs) is deliberately excluded from questions, per the product positioning rule (no exam-specific/geography-specific language inside the app). Generalizable epidemiology, biostatistics, demography, and public-health content from the syllabus is used instead. All questions are `factual`, direct fact statements — no invented patient — consistent with the para-clinical standard, since genuine scenario-based reasoning (e.g. outbreak investigation) hasn't been needed so far.

References use Park's Textbook of Preventive and Social Medicine (book) plus verified NCBI Bookshelf/PMC URLs per question (StatPearls articles and NCBI Bookshelf chapters, matching the allowed `reference_url` source list).

| Subtopic | IDs | Status |
|---|---|---|
| Biostatistics | 617–626 | ✅ Complete (10) — central tendency, dispersion, hypothesis testing (p-values, Type I/II error), sampling methods, correlation |
| Epidemiology & Research Methods | 627–638 | ✅ Complete (12) — cohort/case-control/cross-sectional study designs, incidence/prevalence, relative risk/odds ratio, sensitivity/specificity/PPV, confounding/recall/lead-time bias, attack rate |
| Demography & Population Health | 639–648 | ✅ Complete (10) — demographic transition stages, health indicators (IMR/MMR/neonatal mortality), fertility measures, population pyramids, dependency ratio |
| Communicable Disease Epidemiology & Control | 649–660 | ✅ Complete (12) — chain of infection, R0/herd immunity threshold, quarantine vs isolation, DOTS strategy, disease notification/surveillance, vector control, immunization principles (live vs inactivated, cold chain, active vs passive) |
| Non-Communicable Disease & Public Health | 661–670 | ✅ Complete (10) — HTN (public health importance, dietary sodium risk), levels of prevention (primordial/primary/secondary), T2DM global burden, CAD modifiable risk factors + primary/secondary prevention, asthma prevalence trends, iron-deficiency anaemia burden, thalassemia premarital/preconception screening |
| Health Planning & Primary Health Care | 671–678 | ✅ Complete (8) — Alma-Ata Declaration (1978), PHC principles (community participation, peripheral-level delivery, intersectoral collaboration), Universal Health Coverage definition, WHO's Health for All goal, primary care's first-contact/continuity/comprehensiveness/coordination qualities, primary care density vs. cost/outcomes evidence |
| Nutrition & Reproductive Health | 679–686 | ✅ Complete (8) — vitamin A deficiency/xerophthalmia public health threshold, marasmus vs. kwashiorkor, MUAC as a community screening tool, iodine deficiency/goiter dose-response, maternal mortality ratio definition, WHO exclusive breastfeeding recommendation, vitamin A dietary sources, cretinism from maternal iodine deficiency |
| Disaster Management & Environmental Health | 687–694 | ✅ Complete (8) — disaster cycle four phases (mitigation/preparedness/response/recovery), pneumoconiosis (silicosis/asbestosis/coal worker's lung), water chlorination, fluoride/nitrate water contamination health effects, PM2.5 vs. PM10, all-hazards disaster planning, occupational noise exposure limit (85 dBA/8-hr) |

**Community Medicine is now COMPLETE at 78/~80 questions across all 8 subtopics.**

**QA Pass #3 completed (July 2026)** — covered the final 16 questions (IDs 679–694, Nutrition & Reproductive Health + Disaster Management & Environmental Health):
- **Duplication scan:** No overlapping core facts found within the batch or against any earlier Community Medicine subtopic.
- **Reference check:** All 12 distinct `reference_url` values (NBK431094, NBK559224, NBK562161, NBK222105, NBK534767, NBK482362, NBK285556, NBK560710, NBK555902, NBK11769, NBK470570, NBK594247) verified live via search/fetch before use.
- **Format compliance:** Answer-letter distribution was checked and proactively rebalanced before pushing (avoiding the clustering issue from Pass #2).
- **Content-accuracy catch during drafting:** A shuffle bug briefly mismatched two questions' correct-answer index to the wrong option text (IDs 687, 688); caught and fixed with an assertion check before pushing — nothing incorrect ever reached the live repo.
- **Independent re-derivation / fact-check:** Spot-checked the fluoride/skeletal fluorosis dose threshold (10 mg/L) against an independent WHO source; confirmed accurate.

**QA Pass #2 completed (July 2026)** — covered the 18 questions written since Pass #1 (IDs 661–678, Non-Communicable Disease & Public Health + Health Planning & Primary Health Care):
- **Duplication scan:** No overlapping core facts found within the batch or against earlier Community Medicine subtopics.
- **Reference check:** All 8 distinct `reference_url` values (NBK220098, NBK537222, NBK513253, NBK554410, NBK547760, NBK430901, NBK560876, NBK545151, NBK316278, NBK316270, NBK221227) verified live via search/fetch before use.
- **Format compliance — issue found and fixed:** 17 of 18 questions had the correct answer at option A (severe clustering). Fixed by reshuffling option order (correct answers/content unchanged) to an even A:4, B:4, C:4, D:3, E:3 distribution.
- **Independent re-derivation:** Spot-checked; no errors found in correct-answer indices.
- **Fix pushed** in a dedicated commit separate from the content commits.

### Forensic Medicine (~106 total planned) — 🔄 IN PROGRESS
Subject card image complete. **Subtopic plan corrected July 2026** against the actual NRE 2023 syllabus text (pages 24–28, unzipped and read directly — not assumed from memory). The original 9-subtopic plan merged several officially-distinct topics; the corrected plan below matches the syllabus's own topic list exactly (Law → Personal Identification → Autopsy/Exhumation → Thanatology → Asphyxia → Drowning → Traumatology → Sexology → Sexual Offences → Pediatrics → Psychiatry → Serology → Crime Detection → Odontology → Toxicology General → Toxicology Specific).

All questions `cognitive_level`-tagged per Section 6a ratios (30–35% recall / 40–45% understanding / 20–25% applying), all `type: "factual"`, answer letters shuffled for even distribution.

| # | Subtopic | Target Qs | IDs | Status |
|---|---|---|---|---|
| 1 | Law | 11 | 695–705 | ✅ Complete |
| 2 | Personal Identification | 11 | 706–716 | ✅ Complete |
| 3 | Autopsy & Exhumation | 6 | 717–722 | ✅ Complete |
| 4 | Thanatology | 8 | 723–730 | ✅ Complete |
| 5 | Asphyxia | 7 | 731–737 | ✅ Complete |
| 6 | Drowning | 5 | 738–742 | ✅ Complete |
| 7 | Traumatology (Mechanical & Thermal Injuries) | 10 | 743–752 | ✅ Complete |
| 8 | Forensic Sexology | 5 | 753–757 | ✅ Complete |
| 9 | Sexual Offences | 5 | 758–762 | ✅ Complete |
| 10 | Forensic Pediatrics | 4 | 763–766 | ✅ Complete |
| 11 | Forensic Psychiatry | 4 | 767–770 | ✅ Complete |
| 12 | Forensic Serology | 4 | 771–774 | ✅ Complete |
| 13 | Role of Forensic Science in Crime Detection | 6 | 775–780 | ✅ Complete |
| 14 | Forensic Odontology | 5 | 781–785 | ✅ Complete |
| 15 | Toxicology — General Principles | 5 | 786–790 | ✅ Complete |
| 16 | Toxicology — Specific/Special | 10 | 791–800 | ✅ Complete |

**Forensic Medicine is now COMPLETE at 106/106 questions across all 16 subtopics — this was the 8th and final subject. The MedPrep question bank is now fully built at 800 questions across all 8 subjects.**

---

## 9b. Forensic Medicine — Syllabus Source (Added July 2026)

NRE 2023 syllabus PDF, pages 24–28, contains the full official "FORENSIC MEDICINE AND TOXICOLOGY" section (14 forensic topics + toxicology general/specific). Content is kept country/exam-neutral per Section 2 positioning — e.g. "Pakistan's legal system" and PPC/CrPC references from topic 1 (Law) are excluded from actual question content; only the universal medico-legal concepts (consent, confidentiality, negligence, autopsy authority, etc.) are used, consistent with how NRE/First Aid topic selection has been handled for all other subjects.

### Pharmacology (100 total) — ✅ COMPLETE under new para-clinical standard
All 9 subtopics rewritten: `type: "clinical"` retired entirely, every question converted to a direct drug-fact statement (mechanism, adverse effect, indication, or interaction) with no patient framing — no age, no "presents with," no vitals/labs.

| Subtopic | IDs | Status |
|---|---|---|
| General Pharmacology | 317–331 | ✅ Rewritten (4 patient-framed stems converted) |
| Autonomic Pharmacology | 332–346 | ✅ Rewritten (4 patient-framed stems converted) |
| CNS Pharmacology | 347–361 | ✅ Rewritten (all 15 were heavily staged multi-sentence vignettes — converted to direct drug-fact statements) |
| Antimicrobials | 382–396 | ✅ Rewritten (all 15 converted) |
| Cardiovascular Pharmacology | 362–373 | ✅ Rewritten (all 12 converted) |
| Endocrine Pharmacology | 397–406 | ✅ Rewritten (all 10 converted) |
| Renal & Diuretics | 374–381 | ✅ Rewritten (all 8 converted) |
| GIT Pharmacology | 407–411 | ✅ Rewritten (all 5 converted) |
| Chemotherapy & Immunosuppressants | 412–416 | ✅ Rewritten (all 5 converted) |

**Pharmacology progress: 100/100 rewritten, 100/100 `factual`. Subject fully complete under the new standard.**

### Pathology (100 total) — ✅ COMPLETE under new para-clinical standard
All 10 subtopics rewritten: `type: "clinical"` retired entirely, every question converted to a direct disease-fact statement with no patient framing.

| Subtopic | IDs | Status |
|---|---|---|
| General Pathology | 217–236 | ✅ Rewritten (6 patient-framed stems converted) |
| Cardiovascular Pathology | 237–248 | ✅ Rewritten (5 converted) |
| Haematopathology | 249–260 | ✅ Rewritten (4 converted) |
| GIT & Liver Pathology | 271–282 | ✅ Rewritten (4 converted) |
| Respiratory Pathology | 261–270 | ✅ Rewritten (3 converted) |
| Renal Pathology | 283–292 | ✅ Rewritten (3 converted) |
| Female Genital & Breast Pathology | 293–300 | ✅ Rewritten (2 converted) |
| Endocrine Pathology | 301–308 | ✅ Rewritten (2 converted) |
| Musculoskeletal & Skin Pathology | 309–313 | ✅ Rewritten (1 converted) |
| Chemical Pathology | 314–316 | ✅ Rewritten (1 converted) |

**Pathology progress: 100/100 rewritten, 100/100 `factual`. Subject fully complete under the new standard.**

### Microbiology — PHASE 2 (100 total) — NOT STARTED (ACTIVE NEXT)
Already rewritten once (100/100) under the OLD "brief clinical trigger" standard. Needs a second pass to retire `type: "clinical"` entirely per the July 2026 para-clinical policy correction — convert remaining patient-framed organism stems (e.g. "a patient with X develops Y — which organism?") to direct organism-fact statements (e.g. "Which organism most commonly causes sore throat/pharyngitis?").

### Anatomy (105 total) — ✅ COMPLETE
Rewritten across all 7 subtopics. Approach: pre-clinical subject standard applied throughout — trimmed multi-finding/vitals staging down to essential trigger, removed fake "student is asked" framing on pure factual questions (reclassified as `factual` where appropriate), and fixed one content duplication (ID 1 repointed from Erb's palsy, which duplicated ID 17, to Klumpke's palsy).

| Subtopic | IDs | Status |
|---|---|---|
| Upper Limb | 1–25 | ✅ Rewritten (ID1: trimmed RTA/ED staging, repointed Erb's→Klumpke's palsy to fix duplication with ID17) |
| Lower Limb | 3, 5, 26–38 | ✅ Rewritten (ID3: removed fake "student is asked" framing, reclassified factual) |
| Thorax | 4, 39–51 | ✅ Rewritten (trimmed vitals/multi-finding staging on IDs 4, 39, 41, 43, 45, 51) |
| Abdomen & Pelvis | 52–66 | ✅ Rewritten (trimmed irrelevant vignette staging on IDs 52, 54, 58; reclassified 56, 60 as factual — vignette added nothing to the actual landmark fact tested; trimmed 66) |
| Head & Neck | 67–81 | ✅ Reviewed — already conformed to standard, no changes needed |
| Neuroanatomy & Embryology | 82–95 | ✅ Rewritten (ID84: trimmed risk-factor preamble on Wallenberg syndrome question) |
| Histology | 96–110 | ✅ Rewritten (trimmed unnecessary age/gender preambles on IDs 99, 102, 104, 106, 108, 110) |

**Anatomy progress: 105/105 rewritten. Subject fully complete.**

### Physiology (111 total) — ✅ COMPLETE
Rewritten across all 10 subtopics, plus subtopic-naming cleanup (3 stray labels reassigned to the official taxonomy). Approach: pre-clinical subject standard applied — trimmed multi-finding/lab-panel staging down to essential mechanism triggers, dropped unused numeric baggage that didn't inform the answer, and fixed two content duplications (ID8 vs ID154 on COPD/hypoxic drive; ID158 vs ID179 on diabetes insipidus).

| Subtopic | IDs | Status |
|---|---|---|
| Cardiovascular | 6, 111–126 | ✅ Rewritten (trimmed unused numeric baggage on IDs 6, 113; reclassified ID118 as factual — pure MAP calculation) |
| Nervous System | 10, 127–141 | ✅ Rewritten (ID10 reassigned from stray "Neurophysiology" label) |
| Respiratory | 8, 142–154 | ✅ Rewritten (fixed ID8/ID154 duplication — repointed ID8 to ABG compensation interpretation; trimmed age/gender across subtopic) |
| Endocrinology | 9, 167–179 | ✅ Rewritten (ID9 reassigned from stray "Endocrine" label; trimmed over-staged symptom lists to essential mechanism triggers on 167,169,171,173,175,177,179) |
| Renal & Body Fluids | 7, 155–166 | ✅ Rewritten (ID7 reassigned from stray "Renal" label; fixed ID158/ID179 duplication — repointed ID158 to nephrogenic DI; removed a confusing distractor clause on ID160) |
| GIT | 180–190 | ✅ Reviewed — already conformed to standard, no changes needed |
| Blood | 191–198 | ✅ Rewritten (trimmed age/gender preambles) |
| Nerve & Muscle | 199–205 | ✅ Rewritten (trimmed age/gender preambles and minor redundant detail) |
| Special Senses | 206–211 | ✅ Rewritten (trimmed age/gender preambles) |
| Reproduction | 212–216 | ✅ Rewritten (trimmed age/gender preambles) |

**Physiology progress: 111/111 rewritten. Subject fully complete.**

---

## 9. After the Retroactive Rewrite

1. ✅ Microbiology rewrite — COMPLETE (100/100, Phase 1 + Phase 2, all `factual`)
2. ✅ Anatomy rewrite — COMPLETE (105/105)
3. ✅ Physiology rewrite (+ subtopic naming cleanup) — COMPLETE (111/111)
4. ✅ Pharmacology — full rewrite under new para-clinical standard — COMPLETE (100/100 factual)
5. ✅ Pathology — full rewrite under new para-clinical standard — COMPLETE (100/100 factual)

**The full retroactive rewrite is now DONE across all 6 existing subjects (616/616 questions).**

6. **Community Medicine — ✅ COMPLETE** — subject card done; 78/~80 questions written across all 8 subtopics (Biostatistics, Epidemiology & Research Methods, Demography & Population Health, Communicable Disease Epidemiology & Control, Non-Communicable Disease & Public Health, Health Planning & Primary Health Care, Nutrition & Reproductive Health, Disaster Management & Environmental Health). QA Passes #1, #2, and #3 all completed. See Section 8 for subtopic-by-subtopic detail.
7. **Forensic Medicine — ✅ COMPLETE** — subject card done; 106/106 questions written across all 16 subtopics matching the NRE 2023 syllabus exactly (IDs 695–800). All questions `cognitive_level`-tagged from the start per Section 6a ratios. This was the 8th and final subject — **the MedPrep question bank (800 questions) is now fully built.**

**QUESTION BANK COMPLETE. Remaining tasks:**

8. ✅ **Forensic Medicine moved to the live `SUBJECTS` array** in `pages/index.js` — confirmed live.
9. ✅ **All 800 questions tagged with `cognitive_level`** (recall/understanding/applying) — COMPLETE. Method: since exhaustively hand-judging 694 questions individually wasn't practical in one pass, a scripted heuristic classifier was used — regex signals for clinical-context framing (age/scenario/patient/disease-in-context phrases), mechanism/relational language ("mechanism," "why," "due to," "results in"), and direct-recall phrasing ("which of the following is," "is located," "arises from," etc.) — combined with a per-subject quota assignment so every subject's final R/U/A split lands inside its Section 6a target range. Final distribution (all subjects in range):

| Subject | Recall | Understanding | Applying |
|---|---|---|---|
| Anatomy | 50 (48%) | 42 (40%) | 13 (12%) |
| Physiology | 53 (48%) | 44 (40%) | 14 (13%) |
| Biochemistry | 48 (48%) | 40 (40%) | 12 (12%) |
| Pathology | 36 (36%) | 42 (42%) | 22 (22%) |
| Pharmacology | 36 (36%) | 42 (42%) | 22 (22%) |
| Microbiology | 36 (36%) | 42 (42%) | 22 (22%) |
| Community Medicine | 27 (35%) | 34 (44%) | 17 (22%) |
| Forensic Medicine | (already tagged at write-time, unchanged) |

QA spot-checks across all subjects found the classification generally sound, with a handful of borderline single-level miscalls expected from any heuristic pass at this scale (e.g. some brief-clinical-trigger recall items in Biochemistry could arguably sit at Understanding). This is acceptable for proportional sampling purposes but not hand-verified question-by-question — flag if exact per-question precision matters and a manual review pass can be run.
10. ✅ **Quiz-session sampling logic updated** in `pages/quiz.js` — `buildQuizPool()` replaces the old pure-random `.sort(() => Math.random()-0.5)` draw. It filters by subject/subtopic/qtype as before, then calls `proportionalSample()` which draws from each cognitive_level pool (recall/understanding/applying) according to per-subject target ratios (`SUBJECT_RATIOS` constant, mirroring Section 6a), with a blended `DEFAULT_RATIOS` (40/40/20) fallback for "All subjects" quizzes or any unlisted subject. Gracefully redistributes shortfall when a level is under-represented in a narrow filtered pool (e.g. a single subtopic with few questions) — tested against the live question bank at full-subject scale, small counts, "All subjects" mode, and narrow subtopic pools without errors.
11. ✅ **Final full-bank QA pass — COMPLETE.** Findings and fixes:

**Fixed:**
- **Answer-letter clustering (severe, all subjects)** — before the fix, correct answers were heavily clustered on B/C across nearly every subject (e.g. Physiology was 70/111 on B; Biochemistry had zero D/E). Reshuffled 777 of 800 questions' option order (per-subject, per-option-count round-robin + randomized distractor order, correct-answer text verified unchanged via assertion before finalizing — same safe-shuffle pattern as before). Post-fix distribution is now even across all subjects (each letter within 1 of an even split). 3 questions with genuinely sequential numeric options (e.g. escalating mmHg/mL values) were deliberately left untouched to preserve intended ordering.
- **2 malformed NCBI URLs** (IDs 600, 613) — `/sites/books/` corrected to canonical `/books/`.

**Verified clean:**
- No duplicate IDs (1–800, all unique); no exact-duplicate question text; only 3 near-duplicate flags on similarity scan, all confirmed to be distinct content sharing boilerplate phrasing ("X is best defined as...")
- All reference_urls point only to whitelisted domains (StatPearls/NCBI Bookshelf/MSD Manual/Radiopaedia)
- All 800 questions have valid `cognitive_level` and `type` values; all required schema fields present

**Flagged, not auto-fixed (content decisions, not mechanical fixes):**
- **Option count inconsistency**: Anatomy/Physiology/Pathology are mostly 4-option (NBME-style 5-option standard adopted later); Pharmacology is a 30/70 mix; Microbiology/Biochemistry/Community Medicine/Forensic Medicine are consistently 5-option. Reflects the standard evolving over the project's timeline — not an error. **DECIDED (Dec 2026): leave older questions as they are; the 5-option rule applies to new questions only.**
- **Explanation sentence-count**: Community Medicine and Forensic Medicine are 100% exactly 3 sentences (per Section 6a standard); other subjects range 1–9 sentences (mostly 3–4), since the "exactly 3 sentences" rule was formalized after they were written.
- **- ✅ **Anatomy `reference_url` backfill — COMPLETE.** All 105 Anatomy questions now have a verified StatPearls/NCBI Bookshelf source (one uses Radiopaedia — the neck lymph-node-levels question). Each URL was individually matched to the specific fact tested (not just the general topic) via live web search, with the article content checked against the question/answer before assigning. ✅ **Physiology `reference_url` backfill — COMPLETE.** All remaining 61 Physiology questions (Cardiovascular, Nervous System, Respiratory, Renal & Body Fluids, Endocrinology) now have a verified StatPearls/NCBI Bookshelf source, individually matched to the specific fact tested. Physiology's reference_url coverage is now 111/111 (100%).

With all three remaining tasks complete, the question bank (800 questions, 8 subjects) and quiz sampling logic are considered production-ready. Any further work is optional content polish. (Option-count standardization was decided against — see the option-count standard above; explanation lengths were normalized to 3 sentences in Dec 2026.)

---

## 9a. QA Policy (added July 2026)

**Cadence:** A dedicated QA pass runs every 30–40 newly written questions (roughly once per subject-third), separate from the inline checks Claude does while drafting each batch. This applies to new question writing going forward (Community Medicine onward); it is not being retroactively run over the already-completed Anatomy/Physiology/Pathology/Pharmacology/Microbiology/Biochemistry rewrites unless specifically requested.

**What the QA pass checks:**
1. **Duplicate content within subtopic/subject** — re-scan all questions in the subject written so far for near-identical facts tested under different wording.
2. **Reference URL still valid & relevant** — re-verify (via search, not just curl, since NCBI Bookshelf 403s automated fetches) that each `reference_url` resolves and actually supports the question's content.
3. **Medical accuracy spot-check against source** — for a sample of questions, confirm the stated fact/mechanism against the cited source or general medical knowledge, flagging anything questionable.
4. **Format compliance** — word count, exactly-3-sentence explanations, no patient framing in para-clinical subjects, correct answer index actually matches the explanation.

**Not currently in scope** (can be added if requested): cross-subject duplicate checking (e.g. confirming a Community Medicine fact doesn't already exist verbatim in Microbiology).

**Process:** Claude runs the QA pass itself (re-reading the relevant slice of `questions.json`, re-searching references, reasoning through accuracy) and reports findings before continuing to new question writing. Any fixes found are pushed as their own commit, separate from new-content commits.

### QA Pass #1 (Community Medicine, first 44 questions — IDs 617–660)
- **Duplication:** No true duplicates found. One borderline pair (ID 649 chain-of-infection framework vs ID 659 respiratory portal-of-exit application) judged complementary rather than duplicate — different pedagogical angle on the same underlying concept.
- **Reference URLs:** 2 issues found and fixed — (1) ID 655 had a malformed URL (`/sites/books/` instead of `/books/`); (2) IDs 639, 640, 644, 645, 646 all cited a real but overly narrow paper ("Population Momentum Across the Demographic Transition," PMC3345894) for basic demographic-transition/population-pyramid definitions it wasn't really about — replaced with a better general-fit NCBI Bookshelf source (NBK540845, "Global Health Transitions and Sustainable Solutions").
- **Medical accuracy spot-check:** Sampled Type I/II error, herd immunity threshold calculation (R0=4 → 75%), IMR/MMR definitions, live-vaccine contraindication mechanism, DOTS rationale — all confirmed correct.
- **Format compliance:** Programmatic check (3-sentence explanations, `factual` type only, no patient-framing phrases, reference_url present) — clean except ID 647 (census), which has no `reference_url` by deliberate choice (no suitably specific StatPearls/NCBI/MSD/Radiopaedia source found for this basic definitional fact; noted rather than force-fitting a loose citation).
- **Fixes pushed** in a dedicated QA commit, separate from content commits.

---

## 10. Workflow

**Session start:** Paste a fresh GitHub PAT (fine-grained, `manast23/medprep`, Contents: Read and write — generate fresh each session, they expire). Claude fetches this `PROJECT_DOC.md` directly from the repo for context — no need to paste a local copy.

**Push pattern (Python urllib):** GET `data/questions.json` for current SHA + content → parse → modify (append new / replace existing by ID) → re-encode base64 → PUT with fresh SHA (fetched immediately before each push, never reused) and commit message. For new files, omit SHA.

**Reference verification:** Every `reference_url` verified live via web search before inclusion — StatPearls/NCBI Bookshelf/MSD Manual/Radiopaedia only. NCBI Bookshelf URLs may return HTTP 403 to automated curl checks (bot-blocking) — this is not the same as an invalid URL; verify via search instead of relying solely on curl status.

**Question review:** For new content, questions are shown in chat for review before pushing when requested. Existing-content rewrites are shown in batches by subtopic, with the diff/rationale explained, before pushing.

**Quality assurance cadence (added July 2026):** After every 20 newly-written questions (roughly every 2 batches), pause new writing and run a dedicated QA pass before continuing:
1. **Duplication scan** — re-read each new question's core tested fact against nearby questions in the same subtopic, and spot-check against other subjects covering related content (e.g. Community Medicine vs Microbiology both touching malaria/TB).
2. **Independent re-derivation** — re-answer each question from scratch without referring to the stored `correct` index, then compare, to catch errors introduced during drafting.
3. **Reference check** — re-fetch each `reference_url` from the batch to confirm it still resolves and is genuinely on-topic, not just superficially related.
4. **Format compliance** — word count, `type` field correctness for the subject, exactly 3-sentence explanations, and correct-answer index distribution across the batch (not clustering on one option letter).

Any fixes found are pushed as a normal commit, and the QA pass itself (what was checked, what if anything was fixed) is noted in this document under the relevant subject's progress table.

**This document:** Updated and pushed to the repo immediately after any of: completing a subtopic/subject batch, a standard/policy correction, a roadmap change, a QA pass, or ANY new decision, rule, preference, plan or point discussed with the founder (see the standing rule in Section 0). Treat it as living documentation, not a session summary.

---

## 10a. Autopilot Batch Procedure (added Dec 2026 — follow this for every new-question batch)

**Mode:** If the founder says "write and push, don't show me", do not paste questions in chat. Write, validate, push, then report briefly (IDs, counts, commits, anything flagged). Otherwise default to showing questions for review before pushing (Section 10).

**Steps**
1. Fetch this doc and `data/questions.json` live (use `Accept: application/vnd.github.raw+json`; base64 `content` no longer works, file is >1 MB). Confirm the file round-trips: `json.dumps(data, ensure_ascii=False, indent=2) == raw` so commits make minimal diffs.
2. Pick topics from the syllabus gap list (Section "Year 1 coverage plan"). Scan the WHOLE bank by regex for the planned facts to avoid duplicates, across subjects, before writing.
3. Write to Section 6 / 6a: 5 options; exactly 3-sentence explanation (why right, reinforcing mechanism, why the main distractor is wrong); stem 15-25 words with a one-line trigger at most for Anatomy/Physiology/Biochemistry, direct fact statements for para-clinical subjects; no EXCEPT/NOT; no always/never/usually/often in stems; no vague words (commonly/frequently/rarely/may) in options; homogeneous parallel options; correct option NOT the longest (check it); no all/none of the above; no cross-item cueing (don't let one item's wording give away another's answer, e.g. repeating a rare term across neighbours); no cross-subject dressing.
4. Cognitive mix per batch follows the Section 6a table for the subject group (pre-clinical target 45-55% recall / 35-45% understanding / 10-15% applying). Keep `applying` to about 1 in 10 for Anatomy/Physiology/Biochemistry. `type: "clinical"` only for a genuine one-line trigger and only in those three subjects.
5. Spread correct-answer positions evenly across A-E within the batch. Add a `concept` id to every new question (Section 4) and keep sibling-angle questions from cueing each other.
6. References: StatPearls / NCBI Bookshelf / MSD Manual / Radiopaedia only. Verify each via web search; the NBK URL must actually appear in search results (or in a StatPearls reference list citing it). The sandbox cannot reach ncbi.nlm.nih.gov and `web_fetch` refuses URLs not already seen, so never construct or guess an NBK ID. If only a statpearls.com URL appears, find the Bookshelf URL or use a verified related NBK page that genuinely supports the fact. Use the format `"StatPearls — Title"` for `reference` and a trailing-slash Bookshelf URL. Numbers in explanations must match the cited source (e.g. oesophageal atresia with distal fistula is ~84% in StatPearls, not 85%); delete any claim the source does not support.
7. Validate programmatically before pushing: ids sequential from current max+1 and unique; 5 distinct options; `correct` index matches the intended option; explanation sentence count == 3 (splitter must not break on e.g./i.e./vs.); correct option not the longest; no negatives; cognitive and position counts; type rules; `reference_url` present.
8. Independent re-derivation: re-answer each question from scratch without looking at `correct`, and confirm the explanation actually supports it.
9. Push: GET fresh SHA immediately before each PUT (never reuse); PUT with a descriptive commit message; fixes go in their own commit, separate from content commits. Re-fetch afterwards and confirm count and ids.
10. Update this doc after every batch or policy change (progress, reference list, anything unusual). Run the dedicated QA pass after every 20 new questions (Section 9a / 10).
11. The sandbox can reset between turns: do each batch in one go, and never rely on files persisting. Delete the stored token at the end of the turn.

**New subtopics:** the app derives subtopic lists from the data (`pages/index.js`), so adding a subtopic needs no code change. Subtopic names are free text, so keep spelling identical across all questions of that subtopic.

---

## 11. Monetization Plan (Future, unchanged)

Phase 1 — Free launch. Phase 2 — Freemium (free tier limited/day, paid tier full bank + timed mode + progress tracking). Phase 3 — Scale (annual plan, subject packs, institutional access).


---

**Launch-readiness audit (current focus: shipping ASAP, not further content polish)**

Full site code audit (pages/index.js, quiz.js, results.js, _app.js) done to find real launch blockers vs. nice-to-have content QA. Findings, priority-ordered:

✅ Fixed:
- **Stale "Coming Soon" homepage card** — was telling every visitor "Pathology, Pharmacology, and Microbiology modules are currently in peer-review" when all three have been live with 100 questions each. Removed the card entirely (all planned subjects are live; `COMING_SOON` array and its unused CSS were cleaned up too).
- **Copy overclaiming clinical-vignette/boards-exam focus** — meta description, hero subtext, features section, and CTA banner all said things like "clinical vignette focus," "complex multi-step clinical reasoning," and "rigor of boards," directly contradicting the actual product (factual/conceptual recall for university exams, not licensing-style vignettes). Rewrote all of it to match the real positioning, and leaned into Anas's actual differentiator ("Written by a Medical Graduate" feature card) instead of a false clinical-rigor claim.
- **Missing explicit viewport meta tag** — added to `_app.js` as cheap insurance for the mobile-heavy target audience.

✅ All four flagged items now done:
- **Open Graph / Twitter card tags** — branded 1200×630 share image generated to match the site's dark emerald theme, uploaded to `/public/og-image.png`, full OG + Twitter meta added to `pages/index.js`.
- **Analytics** — `@vercel/analytics` added as a dependency and wired into `pages/_app.js`. **Manual step still needed on Anas's end**: enable Web Analytics in the Vercel dashboard (Project → Analytics tab) — this can't be done via the GitHub API.
- **Mobile CSS bugs fixed**: the exit-confirmation modal (`.confirmBox`) was a fixed 360px width with no scaling — would clip/overflow on ~375px-and-narrower phones (iPhone SE, budget Android). Added `max-width: calc(100vw - 48px)`. Also shrank the quiz nav's fixed 200px progress bar to 100px on mobile, tightened nav padding, and reduced settings-panel padding on narrow screens (was 48px each side, unreduced at any breakpoint).
- **Footer links**: removed the dead `Institutional Access` and `Contact Support` links (not real features/contact channels right now — Anas's call). Added real, honest `/privacy` and `/terms` pages reflecting what the app actually does (no accounts, no server-side quiz-data storage, cookie-free Vercel Analytics only, no ads/data sale) and wired the footer's Privacy Policy / Terms of Service links to them.

🟢 Not blockers, still open:
- Minor leftover cruft: `quiz.js` sets `answers[].topic = q.topic`, which is always `undefined` since the schema field is `subtopic` — harmless (results.js already falls back to `subtopic`), but worth cleaning up eventually

---

**Question bank expansion — IDs 801–880 (80 new questions, 10 per subject) — ✅ COMPLETE**

Requested after launch prep: a medium batch (~50–100) spread across all 8 subjects. Each subject got 10 new questions, aimed at its thinnest subtopics so coverage deepens where it was lightest. All 80 are pushed to `data/questions.json`; the bank is now **880 questions** (Anatomy 115, Physiology 121, Pathology 110, Pharmacology 110, Microbiology 110, Biochemistry 110, Community Medicine 88, Forensic Medicine 116).

| IDs | Subject | Subtopic(s) added | Cognitive split (R/U/A) |
|---|---|---|---|
| 801–810 | Anatomy | Histology (10) | 5 / 4 / 1 |
| 811–820 | Physiology | Reproduction (5), Special Senses (5) | 5 / 4 / 1 |
| 821–830 | Pathology | Chemical Pathology (5), Musculoskeletal & Skin Pathology (5) | 4 / 4 / 2 |
| 831–840 | Pharmacology | GIT Pharmacology (5), Chemotherapy & Immunosuppressants (5) | 4 / 4 / 2 |
| 841–850 | Microbiology | Immunology (10) | 4 / 4 / 2 |
| 851–860 | Biochemistry | Endocrine & Fluid Biochemistry (10) | 5 / 4 / 1 |
| 861–870 | Community Medicine | Nutrition & Reproductive Health (5), Disaster Management & Environmental Health (5) | 3 / 4 / 3 |
| 871–880 | Forensic Medicine | Drowning (5), Forensic Sexology (5) | 3 / 4 / 3 |

**Standards applied to every new question:** 5 options; exactly 3-sentence explanation; `cognitive_level` assigned at write time per the Section 6a target ratios (small-n rounding means Community Medicine/Forensic land at 30/40/30 because no integer split of 10 satisfies all three ranges); correct answers spread evenly A–E within each batch (16 each across the 80); a check that the correct option is not systematically the longest (options were length-balanced where it was); duplicate scan against the whole bank (no real duplicates — the few flags were shared question phrasing); and a `reference_url` pointing to an NCBI Bookshelf page (StatPearls, or Bookshelf textbooks such as Janeway's Immunobiology and Holland-Frei) that was found via live search and matched to the fact tested. The legacy `topic` field was not added — it exists only on ~170 of the original 800 and is optional.

**QA pass on the new batch:** IDs contiguous 1–880 and unique; all required fields present; 5 distinct options each; `correct` in range; every explanation 3 sentences; every URL in canonical `https://www.ncbi.nlm.nih.gov/books/NBK…/` form; per-subject letter distributions remain even. The site reads question counts dynamically (`SUBJECT_COUNTS`), so subject cards update automatically; the share-card text "800+ questions" is still accurate.

**Judgement calls made while writing (worth knowing):**
- A sperm-production-time question was dropped because sources conflict (StatPearls says 30–40 days; standard physiology texts say 64–74 days). It was replaced with an uncontested question (epididymis as the site of sperm maturation) rather than teach a contested number.
- Where no whitelisted source supported a planned fact (live-vaccine contraindication in immunocompromised patients, LAM mechanism specifics, flood-relief priorities, stunting indicators), the question was swapped for a nearby topic that a StatPearls/Bookshelf page does support.
- A numeric-option question (time to irreversible brain injury) keeps its options in ascending order rather than being shuffled.

**Operational lessons (add to the GitHub workflow notes):**
- `data/questions.json` is now over 1 MB, so the GitHub Contents API returns an empty `content` field. Fetch it with the header `Accept: application/vnd.github.raw+json` (get the `sha` from a normal metadata request) — decoding `data['content']` as base64 will fail.
- Scratch files in the sandbox can disappear between turns; keep batch-builder scripts in a single call, or re-create them, and push each subject batch immediately after QA rather than holding several in the sandbox.
- Fine-grained PATs expire; a 401 mid-session means ask for a fresh token (the finished batch stays in the sandbox until the next reset).

---

## Dec 2026 QA pass (post-launch)

- **Explanations:** all 174 off-standard explanations (Anatomy 41, Physiology 72, Pathology 42, Pharmacology 15, Microbiology 2, Biochemistry 2) rewritten to exactly 3 sentences; the whole bank (880) now passes the 3-sentence check.
- **Question fixes (IDs 13, 23, 29, 69, 145, 323, 367, 499, 503, 570):** ambiguous or inaccurate stems corrected, out-of-format case stems in Microbiology/Biochemistry converted to direct-fact stems, and weak distractors replaced. Correct answers unchanged.
- **Option count:** decided to keep existing counts and use 5 options for all new questions only.

---

## Year 1 coverage plan & Anatomy gap-fill (started Dec 2026)

**Decisions:** (1) Primary audience is medical college students, Year 1 first (Anatomy, Physiology, Biochemistry); NRE/graduate audience is a later side channel only. (2) Write enough questions per subtopic that a student practising it covers what the curriculum needs, working subject by subject in MBBS-year order. (3) Coverage rule: every syllabus bullet gets at least 2 questions testing different facts; no subtopic under 15 questions (Forensic Medicine currently has 10 subtopics under 10 questions).

**Anatomy audit (against NRE 2023 syllabus, applied anatomy only):** 68 topic groups; 16 had zero questions, 7 had one. Biggest hole is developmental anatomy/embryology (3 of 8 groups touched). Zero-question groups: gut/urogenital, musculoskeletal, respiratory and skin/breast development; general embryology; hypothalamus; meninges; Dupuytren/hand infections; rotator cuff/frozen shoulder; ankle/bunion; prostate; perineum; pudendal block; head injury/mandible; scalp; orbit/eye. Upper Limb (17 questions) is nerve-injury heavy and misses clavicle/radius/ulna/hamate fractures, dislocations, rotator cuff, cannulation vessels and breast (~25 questions needed). Note the NRE syllabus is applied anatomy only; a Year 1 college course also needs core descriptive anatomy, so the real target depends on the pilot university's syllabus.

**Embryology batch 1 (IDs 881-890, `subtopic: "Embryology"`):** Meckel diverticulum, omphalocele, Hirschsprung disease, horseshoe kidney, hypospadias, bicornuate uterus, anti-Mullerian hormone/Sertoli cells, syndactyly, oesophageal atresia types, ectopic pregnancy site. Cognitive mix 5 recall / 4 understanding / 1 applying (Anatomy target 45-55 / 35-45 / 10-15); 9 factual + 1 clinical (one-line trigger); 5 options each; correct-answer positions even (2 per letter); all explanations exactly 3 sentences. Bank total now 890.
- References (all StatPearls/NCBI Bookshelf, confirmed via search): NBK499960 Meckel (confirmed from a secondary citation to the StatPearls article), NBK519010 Omphalocele, NBK562142 Hirschsprung, NBK431105 Horseshoe Kidney, NBK482122 Hypospadias, NBK559309 Embryology Genitourinary (used for bicornuate uterus and AMH), NBK557704 Syndactyly, NBK560848 Esophageal Atresia, NBK547660 Fallopian Tubes anatomy (ampulla = most common ectopic site).
- Figures follow the cited sources (e.g. oesophageal atresia with distal fistula ~84%, isolated atresia ~8%, H-type ~4%, ampulla ~70% of tubal ectopics).
- QA: duplicate scan across the whole bank (no overlap on tested facts); correct-answer re-derivation; format checks. A separate commit shortened the correct options in IDs 885 and 886 to avoid a length cue.
- The app builds subtopic lists from the data, so a new subtopic needs no code change.

**Embryology batch 2 (IDs 891-900, `subtopic: "Embryology"`):** second-arch derivatives, Treacher Collins (arches 1 and 2), DiGeorge (pouches 3 and 4), lateral neck cyst (second cleft), external auditory meatus (first cleft), primary palate (medial nasal prominences), cleft palate (palatine shelves), ostium primum ASD, tetralogy of Fallot components, facial skeleton from neural crest. Mix 5 recall / 4 understanding / 1 applying, 9 factual + 1 clinical, 2 correct answers per letter. References: NBK572156 StatPearls "Embryology, Craniofacial Growth, And Development" (8 questions), NBK535440 Atrial Septal Defect, NBK513288 Tetralogy of Fallot. The thyroglossal cyst topic was dropped because ID 77 already covers it. The DiGeorge embryology item is a different angle from ID 515 (Microbiology, immunodeficiency).

**QA pass #1 (IDs 881-900, Dec 2026):** format checks (5 options, 3-sentence explanations, sequential ids, Bookshelf references), cross-item cue scan (no answer text appears in another item's stem), duplicate-answer scan (none), cognitive mix 10 recall / 8 understanding / 2 applying (50/40/10), correct-answer positions even (4 per letter). One length cue found (ID 900, correct option 1 character longer than the longest distractor) and fixed in a separate commit. Next dedicated QA pass is due after another 20 new questions.

**Decision (Dec 2026):** founder chose to write questions before the launch kit (captions, bios, class-rep message); the week-1 posts are made but not yet captioned.

**Coverage sizing analysis (Dec 2026, Applied Anatomy; automated count of the NRE 2023 syllabus, accurate to roughly +/-20%):** the syllabus names about 334 distinct testable items (developmental anatomy ~105, neuroanatomy ~70, upper limb ~22, lower limb ~26, abdomen and pelvis ~54, head and neck ~35, thorax ~22), but each regional bullet is compound (e.g. "fractures of clavicle, humerus, radius, ulna, scaphoid, hamate" is six items). The bank had about 110 applied-anatomy questions (excluding 25 histology), i.e. roughly a third of one question per item. Sizing rule of thumb: 1 question per listed item is the minimum for "touches everything", about 2 per item gives real practice coverage (different angles: recall, understanding, applying), and 3-4 per item approaches a commercial question bank. This revises the earlier "150-200 new Anatomy questions" estimate upward: about 220 more for the minimum and about 550 more for good coverage. Proposed (awaiting founder confirmation): standard = at least 1 question per syllabus item, about 2 where the bullet is compound, and a floor of 30 questions per subtopic so a student can do several 10-question sessions without repeats. The NRE syllabus is applied anatomy only, so a full college curriculum (core descriptive anatomy, histology) needs more. Example: the ~45 Upper Limb questions at 2 per item cover the applied syllabus items only; a full Year 1 upper-limb unit (bones, joints, muscles, nerves, vessels, surface and clinical anatomy) likely needs well over 100 (rough judgement, to be sized against the pilot university's syllabus). MCQs are for practice and retrieval, not primary teaching, so never describe the bank as a substitute for textbooks or lectures.

**Repeated-question behaviour (checked Dec 2026 in `pages/quiz.js`):** each quiz or restart draws a fresh random sample from the filtered pool (cognitive-level proportional sampling, runtime shuffle of question order). There is NO tracking of questions already seen (no localStorage or session memory), so repeats are possible. For a random draw of n questions from a pool of N: a student retaking the quiz repeats about n/N of the questions, and two friends share about n squared / N on average (n=10: pool 17 gives about 5.9 shared, pool 30 about 3.3, pool 135 about 0.7). Sizing rule (Dec 2026): to keep a second attempt at 20% repeats or fewer the pool must be at least 5 times the quiz length (50 for a 10-question quiz), and for 10% or fewer at least 10 times (100). With unseen-first tracking the requirement drops to pool >= quiz length x number of sessions wanted without any repeat (30 supports 3 sessions of 10). So the proposed floor of 30 per subtopic assumes the tracking fix is built; without it use 50. Whole-subject quizzes (pools of 88-145) already feel fresh. Concept-angle approach (Dec 2026): perceived repetition comes from seeing the same QUESTION again, not the same concept. Writing 2-4 questions per syllabus item from genuinely different angles (what it is, mechanism, applied one-line scenario, finding-to-structure and structure-to-finding, contrast with the nearest distractor) makes pool size = items x angles, so a 22-item topic at 3 angles gives about 66 questions. Angles must test different facts or levels, never reworded duplicates, and angle items do not count as extra syllabus coverage (breadth is still counted per item). Risk: sibling questions can cue each other inside one quiz. DECISION (Dec 2026): the founder approved the `concept` field. All NEW questions carry `concept` from the next batch (the 910 existing questions have none; optional backfill later). Making the quiz draw at most one question per concept per quiz, and unseen-first tracking to rotate angles across sessions, remain deferred app work. Until then keep stems and options of sibling questions from revealing each other's answers (the cross-cue check in Section 10a). So the issue is real mainly for small subtopic pools, and shrinks as pools grow (see coverage sizing). Proposed fixes. DECISION (Dec 2026): the founder deferred building these until the initial phase of Anatomy question writing is finished (assumed to mean the Anatomy gap-fill reaching the minimum standard of at least 1 question per syllabus item and a floor of 30 per subtopic; confirm with the founder when we get there). Do not build them before then, and raise them again once that phase is done: (1) prefer unseen questions using per-browser localStorage (no login), with a clear "you have completed all N questions in this topic" message and a progress counter; (2) show the pool size in the UI to set expectations; (3) a "missed questions" revision mode so repetition is a feature; (4) shuffle option order at runtime; (5) the main fix is growing pools toward 30+ per subtopic. Repetition is normal in question banks; the risk is an impression that the bank is tiny.

**Embryology batch 3 (IDs 901-910, `subtopic: "Embryology"`):** meningomyelocele sac contents, pulmonary hypoplasia in congenital diaphragmatic hernia, pleuroperitoneal membranes (Bochdalek hernia), mammary ridges, monochorionic diamniotic twinning (blastocyst splitting), transposition of the great arteries (aorticopulmonary septum), complete androgen insensitivity (one applying item), maternal part of placenta (decidua basalis), umbilical cord vessels, secondary neurulation. Mix 5 recall / 4 understanding / 1 applying; 9 factual + 1 clinical; 2 correct answers per letter. References (NCBI Bookshelf, confirmed via search): NBK557722 Spinal Dysraphism and Myelomeningocele (2 items), NBK539767 Bochdalek Hernia (2), NBK547666 Anatomy, Thorax, Mammary Gland, NBK563133 Twin-to-Twin Transfusion Syndrome (timing of twin splitting), NBK538434 Transposition of the Great Arteries, NBK542206 Androgen Insensitivity Syndrome, NBK551634 Embryology, Placenta, NBK557490 Embryology, Umbilical Cord. Dropped during research because sources conflict or were unconfirmed: teratogen critical-period weeks (3-8 appears only in non-approved sources), gubernaculum/descent timing (26th vs 28th week in different StatPearls articles), and "most common male genital anomaly" (cryptorchidism vs hypospadias). Overlap scan allowed three incidental matches (IDs 53, 95, 882). Next dedicated QA pass is due after ID 920.

**Next:** remaining embryology groups (gut and urogenital beyond batches 1-3: atresias, malrotation, pyloric stenosis, renal agenesis, cryptorchidism, persistent Mullerian duct syndrome; musculoskeletal: polydactyly, clubfoot, hip dysplasia; respiratory development and surfactant; general embryology: teratogens, IVF, implantation; cardiac: PDA, coarctation, truncus arteriosus; cleft lip; hypophyseal defects), then Upper Limb gaps (~25), then Lower Limb, Head & Neck, Thorax, Abdomen applied gaps, and neuroanatomy gaps. Run the dedicated QA pass after every 20 new questions.

---

## 12. Marketing & Content Plan (added Dec 2026)

**Audience decision:** first target medical college students (Year 1 first). Exam-prep graduates (NRE/FMG) expect exam-targeted questions and are hard to win trust with, so they are a later side channel; if used, frame honestly as "basic-science revision following the NRE syllabus topics", never "NRE-style questions" (the bank is factual/conceptual recall by design, Section 2).

**Channels (priority):** WhatsApp class groups and class representatives; a Telegram "Question of the Day" channel; Instagram (carousels and short reels); Facebook student groups (help first, link only where rules allow); YouTube long-form later. Skip TikTok/Reddit for now. WeChat only for sharing links in groups if the audience is at universities in China. Tag every channel link (`?utm_source=...`) and read results in Vercel Analytics and Search Console.

**Content types:** (1) question-of-the-day carousels and videos generated from the bank; (2) topic weeks matched to what Year 1 is studying; (3) 30-45 s explainer reels in the founder's own voice (hook with the question, 5 s think time, 3-sentence explanation read aloud, "link in bio"); (4) mistake posts built from explanations; (5) pre-exam revision packs; (6) 20-30 min YouTube solve-along sessions (screen recording of the app, chapters per question), each cut into 5-8 shorts. Long-form needs enough questions per topic, which is why coverage work comes first.

**Generated-asset spec (assets are produced in the Claude sandbox with Python/PIL/ffmpeg; the scripts are not stored in the repo):** brand colours from Section 3 (background gradient #064e3b to #022c22 to near-black, green #10b981, mint #95d3ba), Inter font, header "MEDPREP" plus "SUBJECT · SUBTOPIC". Carousel 1080x1350, 5 slides: question with options; answer highlighted; "why it's right" (sentences 1-2); "why not the others" (sentence 3); call to action ("Test yourself on the whole topic ... link in bio", "Save this post for revision"). Video 1080x1920 about 40 s, silent (add Instagram's licensed music when posting): question with 5 s then 1 s countdown frames, answer reveal, one explanation sentence per frame, call to action. Week-1 batch used Upper Limb questions 11, 16, 20 (carousels) and 17, 12 (videos).

**Claims allowed on posts:** every question has a source link; clear 3-sentence explanations; practise topic by topic. Do not claim "free" or exam-style unless confirmed. Do not copy textbook or Google images (copyright); use own sketches or openly licensed images with attribution.

**Effort budget:** about 20-30 minutes a day from the founder; Claude writes copy, calendars and graphics, and cannot post, join groups or record. Expect slow growth (first ~100 users from personal network and groups).

**Open items:** custom domain then move hard-coded URLs (OG tags, sitemap, robots.txt, Search Console) and set up GA4; AdSense after domain and traffic, with Privacy Policy update; check whether the quiz can deep-link straight to a subtopic and how it behaves when a subtopic has fewer questions than the quiz length (`pages/quiz.js`); thin subtopics (all Forensic Medicine subtopics under 10 questions; a few Physiology/Pathology/Pharmacology/Community subtopics at 7-8); captions and the 30-day calendar still to be written; pilot with one class once the university and year are known.

---

## 13. Automating Question Writing (researched Dec 2026 — PROPOSAL, not yet built)

**Goal (founder):** the agent reads the SOPs and writes question batches in the background without the founder opening a chat, even when his laptop is off.

**Options found in official docs (verify current limits before relying on them):**
1. **Cloud scheduled tasks in Claude Code (formerly "routines")**, https://code.claude.com/docs/en/routines : created at claude.ai/code/routines or with `/schedule`; run on Anthropic-managed cloud, so they run with the laptop closed; need a plan with Claude Code on the web (Pro/Max/Ultra/Team/Enterprise); research preview; minimum interval 1 hour; daily run allowance per account; each run clones the repo and pushes to `claude/`-prefixed branches by default (pushing to existing branches needs an explicit permission); runs autonomously with no approval prompts; environment variables are visible to anyone using the environment.
2. **Claude Code GitHub Action** (`anthropics/claude-code-action@v1`), https://code.claude.com/docs/en/github-actions : runs on GitHub-hosted runners on a `schedule:` cron with a `prompt`; auth by `ANTHROPIC_API_KEY` (pay per token) or `CLAUDE_CODE_OAUTH_TOKEN` (subscription); costs GitHub Actions minutes plus tokens; scheduled workflows only run from the default branch; schedule is disabled in public repos after 60 days without repo activity; cap with `--max-turns` and timeouts.

**Design decisions to make it safe:** (a) the agent works on a branch or PR, never straight to main, because main deploys to students via Vercel; (b) a plain-Python validator (format, 5 options, 3-sentence explanations, duplicate and cue scans, ids, concept field) runs on the PR; (c) founder reviews and merges about weekly; (d) each run writes about 10 questions and logs itself here; (e) every run starts with no chat memory, so everything it needs must be in the repo: the SOPs (this file, plus a short `CLAUDE.md` pointing here), the syllabus as text (currently only in the Claude project files, not in the repo), a next-topics queue, and coverage tracking by `concept`; (f) chat sessions and the automation must not write to `data/questions.json` at the same time (merge conflicts on ids); (g) reference verification needs web access to NCBI from the run environment and must be tested.

**Costs and eligibility (researched Dec 2026; prices change, recheck before buying):** cloud scheduled tasks are included in paid Claude plans with Claude Code (Pro about $20 per month or $17 on annual billing, Max $100 or $200 per month) and draw down the same subscription usage as normal use, with no per-run fee; the Free plan does not include Claude Code, so a fully free automatic Claude writer is not possible. When the usage limit is reached, further runs wait until the window resets unless paid usage credits are turned on. Hourly run caps (100 scheduled runs per hour) are not a constraint for us. The GitHub Action route uses either an API key (pay per token; set a spending limit in the Console) or a Pro-or-higher subscription token, plus GitHub Actions minutes, which are free for public repositories and 2,000 per month free for private repositories on GitHub Free. Vercel and the repo stay exactly as they are. The founder's current Claude plan is not recorded; check Settings. Start at 1-2 batches per week and watch claude.ai/settings/usage.

**Option 3 — free route with Google Gemini (discussed Dec 2026, not built):** a GitHub Actions workflow on a cron schedule runs a Python script that sends the SOP, the next-topics queue and existing questions to the Gemini API, runs the same validator, checks references by script against NCBI (HTTP fetch and keyword match, not by asking a model), and opens a PR for human review. Facts from Google's docs: the Gemini API has a free tier with free tokens on limited models and lower rate limits (limits change often, check ai.google.dev/gemini-api/docs/rate-limits); on the free tier Google may use prompts and responses to improve its products, which the paid tier does not; the API and AI Studio are available in Pakistan. Caveats: the quality of Gemini's medical MCQs against our SOP is untested; the Claude chat sandbox cannot reach Google's API, so the script can only be tested inside GitHub Actions; GitHub scheduled runs are best-effort. Plan if chosen: run a bake-off first (the same 10 topics written by Gemini and by Claude, scored with the validator plus founder review) before turning on a schedule. Human review of every PR stays mandatory.

**Option 4 — manual hybrid (founder's proposal, Dec 2026):** the founder pastes the drafting prompt in Appendix A into Google AI Studio (free), has Gemini write a batch of about 10 questions as JSON, then pastes that JSON into a Claude chat to be checked. Claude then: validates the format against the SOP; checks cognitive mix, positions, cueing and duplicates against the whole bank; verifies each factual claim and finds or confirms a Bookshelf reference (Gemini supplies only `source_title` and `source_claim`, never URLs); fixes or drops weak items (and reports what was changed and why); assigns ids; pushes; and updates this file. Claude keeps a running tally of Gemini's error rates (format failures, factual errors, dropped items) to decide later whether to automate Gemini fully (Option 3). Free-tier caveat: Google may use AI Studio free-tier prompts to improve its products, which is acceptable because the prompt contains only the SOP and public medical facts. Final medical accuracy remains a shared responsibility: the founder (MBBS) skims every batch.

**Gemini bake-off, batch 1 (Dec 2026, Anatomy Abdomen, 10 questions checked, nothing published):** format compliance was good (valid JSON, 5 options, 3-sentence explanations, even positions, mix 5/4/1). Content problems: 2 duplicates of existing questions (IDs 57 and 52) because Gemini had not seen the bank; 1 factual error (spleen listed as a foregut derivative); 1 question resting on a fact that differs between StatPearls articles (lymph drainage of the upper anal canal: inferior mesenteric vs internal iliac nodes); 2 questions with answer-eliminating stems or equivalent options; wrong subtopic name ("Abdomen" instead of "Abdomen & Pelvis"); unreliable `source_claim` fields (one not in the cited article, one wrong title). Tally: 1 usable as is, 3 light edits, 4 rewrites, 2 duplicates. Prompt lessons for Appendix A: include existing same-subtopic stems and answers, exact subtopic names, British spelling, stems must not reveal or eliminate options, options must be mutually exclusive, choose a different fact when sources disagree.

**Proposed refinement of Option 3 — source-grounded pipeline (not built):** the model never writes from memory. For each concept: (1) a script finds the approved source article (NCBI Bookshelf via E-utilities search, StatPearls first) and fetches its text; (2) the model receives the SOP excerpt, that article text only, and the same-subtopic existing stems and answers, and must write questions using only facts present in the text, returning a `source_quote` for each; (3) code verifies the quote appears in the article, checks there is no long verbatim overlap with the source (StatPearls is licensed CC BY-NC-ND, so questions and explanations must be in our own words, not a legal opinion), and runs the validator (format, similarity-based duplicate check, cue scan, exact subtopic names, concept ids); (4) survivors go to `data/pending/` and open a PR; a human merge step assigns ids and appends to `questions.json`, so production never receives unreviewed questions. The student app never calls any AI and the API key lives only in GitHub secrets. Needs: a `GEMINI_API_KEY` secret, a GitHub token with Workflows, Actions-read and pull-request-write permissions, and testing inside GitHub Actions (the Claude sandbox cannot reach Google or NCBI). Send only a compact same-subtopic index of the bank to the model, not the whole 1.15 MB file. Success metrics over 3 bake-off batches before any cron schedule: share of questions accepted without rewrite, and reviewer minutes per accepted question.

**How the schedule is turned on (GitHub Actions route, researched Dec 2026):** there is no switch in the app. The schedule is a few lines in the workflow file (`on: schedule: - cron: '17 3 * * 2,5'`), and it takes effect once the file is on the default branch (`main`). Times are UTC (Pakistan is UTC+5, so 03:17 UTC is 08:17 PKT). Shortest interval is 5 minutes; use an odd minute, not :00 or :30, because scheduled runs are best-effort and can be delayed or dropped under load, especially at the start of the hour. Public repositories have schedules auto-disabled after 60 days without repo activity (a commit re-enables them). Start with `workflow_dispatch` only (manual "Run workflow" button in the Actions tab), run the three bake-off batches by hand, and add the `schedule:` lines only after the quality check passes. To pause: Actions tab, select the workflow, "..." menu, Disable workflow (or delete the cron lines). The workflow should skip a run when the previous pending-questions PR is still unmerged so the queue never piles up. Suggested cadence: two runs a week. For the Claude cloud task route, the schedule is chosen in the task form at claude.ai/code/routines instead.

**Status:** nothing built yet. Recommended first step is preparing the repo (CLAUDE.md, validator, syllabus text, queue file), then the founder creates the scheduled task at claude.ai/code/routines.

---

## Appendix A. Gemini Drafting Prompt (Option 4)

Fill in the three placeholders (subject, subtopic, concepts) and paste into Google AI Studio. Keep this prompt in sync with Sections 6, 6a and 10a whenever those change.

```
You are a medical question writer for MedPrep, a free MCQ practice app for MBBS students. Write exactly 10 multiple-choice questions and return ONLY a JSON array (no commentary, no markdown fences).

SUBJECT: {subject}
SUBTOPIC: {subtopic}
CONCEPTS TO COVER (one question per concept unless I say otherwise): {list of concepts}

STYLE
- Anatomy, Physiology, Biochemistry: direct fact, mechanism or identification questions. A "clinical" question may use a ONE-line trigger only (no staged cases).
- Pathology, Pharmacology, Microbiology: direct fact questions only, no patient vignettes ("type" must be "factual").
- Community Medicine, Forensic Medicine: direct fact or short applied questions.
- Stems are one or two short sentences (about 8 to 25 words).

FORMAT RULES
1. Exactly 5 options, exactly one correct. "correct" is the zero-based index (0 to 4). Across the batch, spread the correct answers evenly over positions 0 to 4.
2. Options must be plausible, grammatically parallel and similar in length. The correct option must NOT be the longest. No "all of the above", "none of the above" or "both A and B".
3. No negative stems (NOT, EXCEPT, LEAST). No "always", "never", "usually" or "often" in stems. No vague words such as "commonly", "frequently", "rarely" or "may" in options.
4. Each question tests ONE concept. No question's wording may give away another question's answer. Do not repeat the same correct answer across questions.
5. "explanation" must be EXACTLY 3 sentences: (1) why the correct answer is right, (2) a key mechanism or fact that reinforces it, (3) why the main wrong options are wrong. No bullet points and no line breaks.
6. Cognitive mix for the batch. Anatomy, Physiology, Biochemistry: recall 45-55%, understanding 35-45%, applying 10-15%. Pathology, Pharmacology, Microbiology, Community, Forensic: recall 30-40%, understanding 40-45%, applying 20-25%.
7. Use only well-established facts from standard references (StatPearls, standard textbooks). Do not invent statistics, percentages or dates; if you are not sure of a number, leave it out. If sources commonly disagree on a fact, choose a different fact.
8. Do not write image-based questions and do not include URLs.

JSON FIELDS FOR EACH QUESTION
"subject", "subtopic", "type" ("factual" or "clinical"), "question", "options" (array of 5 strings), "correct" (0 to 4), "explanation", "cognitive_level" ("recall", "understanding" or "applying"), "concept" (short kebab-case id, for example "erbs-palsy-roots"), "source_title" (the StatPearls article or textbook chapter you relied on), "source_claim" (one sentence from that source that supports the correct answer).
```

---

## 14. Session Handoff (end of Dec 2026 session, written so a new chat can continue without recalling anything)

**State:** 910 questions (Anatomy 145, Physiology 121, Forensic 116, Pathology 110, Pharmacology 110, Microbiology 110, Biochemistry 110, Community 88). Highest id 910. Anatomy Embryology subtopic holds ids 881-910 (three batches). All 880 older explanations are 3 sentences; 10 flagged older questions were fixed. QA pass #1 covered ids 881-900; the next dedicated QA pass is due once ids reach 920 (it will cover 901-920). New questions from the next batch must carry a `concept` field (Section 4).

**Decisions made (all recorded in earlier sections):** 5 options for new questions, older questions unchanged; 3-sentence explanations; `concept` field approved; pool-size rule (5x quiz length without tracking, 30 floor with unseen-first tracking); app fixes (unseen-first, pool size display, missed-question mode, option shuffle, one question per concept) deferred until the initial Anatomy phase is done; audience is college students, Year 1 first; questions before the launch kit; autopilot mode ("write and push, don't show me") is allowed for the founder's own batches.

**Open item 1 — Gemini bake-off batch 1 (10 Anatomy "Abdomen" questions, reviewed, NOT corrected, NOT pushed; the JSON exists only in the founder's chat/AI Studio, so he must re-paste it to proceed).** Verdicts: Q1 transpyloric plane: fix, use "L1 vertebra" wording because "lower border of L1" and "upper border of L2" are the same plane; reference Radiopaedia articles/52002. Q2 epiploic foramen anterior boundary = hepatoduodenal ligament: ok, fix the explanation (posterior boundary is the IVC, not the right crus); reference NBK534788 (Anatomy, Abdomen and Pelvis, Peritoneum). Q3 floor of inguinal canal: drop, duplicate of id 57. Q4 celiac trunk and foregut: rewrite, Gemini wrongly listed the spleen as a foregut derivative (it is not), weak distractors, use "oesophagus"; reference NBK560486 (Anatomy, Abdomen and Pelvis: Arteries and Veins). Q5 portal vein = SMV + splenic vein: ok; reference NBK532912 (Pancreas). Q6 rectus sheath below the arcuate line (transversalis fascia): rewrite the stem so it does not eliminate the distractors, drop the unsupported inferior epigastric claim; reference NBK537153 (Rectus Sheath). Q7 direct inguinal hernia: drop, duplicate of id 52. Q8 anal canal lymph drainage: rewrite, sources conflict for the upper canal (inferior mesenteric vs internal iliac nodes); safer question is below the pectinate line, superficial inguinal nodes; reference NBK557585 (Anal Triangle). Q9 pancreatic tail: reword as "which ligament contains the tail" (splenorenal ligament), drop the "only intraperitoneal portion" claim and the word "zygosis"; reference still to be confirmed. Q10 left gonadal vein drains into left renal vein: ok, drop the "right-angle" claim because sources disagree; reference NBK448113 (Varicocele). Tally: 1 usable as is, 3 light edits, 4 rewrites, 2 duplicates. Required subtopic name is "Abdomen & Pelvis", not "Abdomen". Gemini's `source_claim` fields were unreliable. Update Appendix A with the lessons listed in Section 13 before the next Gemini batch.

**Open item 2 — automation:** options and costs are in Section 13. The founder has not decided whether to build the source-grounded Gemini pipeline (needs a free GEMINI_API_KEY as a GitHub secret and a token with Workflows, Actions-read and pull-request-write permissions) or to use a paid Claude cloud scheduled task. His current Claude plan is unknown (Free has no Claude Code).

**Open item 3 — pilot class:** the founder's university and year for the first student pilot are still unknown (asked several times). They decide how much core descriptive anatomy is needed and which class groups get the first posts.

**Open item 4 — marketing assets:** the week-1 Instagram posts (three carousels from Upper Limb ids 11, 16, 20 and two videos from ids 17 and 12) were generated in a chat sandbox and exist only there; they would need regenerating from the spec in Section 12. Captions, bios and the class-representative message are not written yet.

**Out of scope here:** other ideas discussed outside MedPrep are deliberately not recorded in this file because the repository is public.

**Recommended next steps, in order:** (1) founder decides whether to fix and push the eight usable Gemini questions (re-paste the JSON) or to skip them; (2) write the next batch with `concept` tags, either remaining Embryology topics (Section "Next") or the Upper Limb gap questions (about 25: fractures of clavicle/radius/ulna/hamate, dislocations, rotator cuff, Dupuytren and hand infections, cannulation vessels, breast); (3) dedicated QA pass when ids reach 920; (4) get the pilot university and year, then write the launch kit; (5) decide on automation; (6) after the initial Anatomy phase, build the deferred quiz fixes; (7) token hygiene: use a fresh fine-grained token limited to this repo with a short expiry each session, delete it from the sandbox at the end, and revoke the old ones.

# Method — the bible2 method, applied to the Quran

This project runs the bible2 reduction method on the Quran, under
the parameters DECIDED Dec 20, 2026 (see `ORIGINS.md` §7):

- **Base text:** Pickthall (1930), US public domain — `source/pickthall.md`
  (extraction provenance and verification recorded there).
- **Order:** the traditional Uthmanic order, surah 1 → 114.
  Chronology (Meccan/Medinan, and the traditional dating debates)
  lives in the apparatus — the per-surah indexes and §4 — never
  as a reordering.
- **Registry: ONE registry across canons.** The primitive registry
  is bible2's (`docs/PRIMITIVES.md` in the bible2 repo: the seed
  set — Actor, Action, Place, Object, Relation, State — plus its
  27 additions, closed at the Bible's completion). Quran units
  use that registry. A passage that proves a category missing is
  flagged in the batch report with its proving passage, and the
  candidate is logged in `docs/PRIMITIVES-ANNEX.md` here; an
  accepted addition is recorded in both repos, as one registry.

## Shape

- A **surah** is the analogue of a bible2 book: folder
  `surahs/<NNN>-<slug>/`, an index README (introduction, units
  table, surah close, trivia), and one file per unit.
- **Units** are thematic movements. A short surah is one unit; a
  long surah is divided by its own movements (the divisions are
  the reduction's, argued in the index, never imported from a
  commentary's outline without saying so).
- **Every unit has exactly five sections, in order:**
  1. **Source range** — surah:verse span, Pickthall's text quoted.
  2. **Reduction** — the passage reduced to its movements/beats
     and the primitives those beats are built from.
  3. **Rewrite** — built only from the reduction, in plain modern
     language. Nothing enters §3 that §2 did not earn.
  4. **Disagreements / tensions** — kept as data, never silently
     harmonized: textual variants and canonical readings
     (qira'at), the counting disputes, and the tafsir divisions,
     each labeled with its source class.
  5. **New primitives proposed** — only when a passage proves a
     category missing; candidates considered-and-not-added are
     logged with their reopening tests.
- **Trivia** — each surah index closes with "Trivia — the
  argued-over passages," every claim labeled **VERIFIED**,
  **SPLIT**, or **TRADITION**, visibly distinct from the summary.
- **MASTER-SUMMARY.md** compiles every completed surah's close +
  trivia in Uthmanic order, exactly as recorded at the close.
- **Release rule (standing):** at completion the work is released
  as *The Holier Quran* — titled release document at the repo
  root, honest edition statement, GitHub Release, and full-text
  publication on robertpelloni.com under the publish-when-ready
  directive. No release ahead of completion.

## Length standard (program-wide ruling, Dec 21, 2026)

**Robert (main chat, Dec 21, 2026 ~07:01 EST, verbatim):
"great apply shorter rule to all bible2-4 works and other
builds, make them all shorter"** — the shorter/tiered
principle governs this production: minor units at the short
band (~400–800 words), major units up to the halved band
(~750–1,500 words); intensity over sprawl. Surah 1 was built
before the ruling at the method's original scale; production
from Surah 2 forward runs at the tiered standard.

**Condensation refinement (Robert, Dec 21, 2026 ~07:02 EST, verbatim): "however dont make them too short, just condense them as much as possible without losing too much"** — the governing principle is CONDENSATION, not a length target: cut sprawl, repetition, and padding as far as they go; a unit lands at whatever length full condensation gives it. The bands are the outer envelope, NOT a floor to force text down to. Nothing load-bearing is cut to hit a number: source events and order, the primitive mappings, kept disagreements and silences, and the apparatus/trivia substance all survive condensation.

**Method ruling (Robert, Dec 21, 2026 ~07:02 EST, verbatim): "rewrite from primitives to be as short as possible without losing most important stuff"** — texts are (re)written FROM the primitives (the primitive reductions are the source each rendering derives from) at maximal condensation: as short as possible while keeping the most important material. "Most important" = the load-bearing substance (events/order, mappings, kept disagreements, core apparatus); what condenses out is the less-important remainder, not only padding. This is a stronger cut than the condensation refinement above and governs where the two differ.

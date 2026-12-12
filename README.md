# Confusable Drugs · Cebuano LASA review portal

This repository supports the **Binisaya-Calibrated Similarity** thesis. The portal collects independent judgments on look-alike and sound-alike (LASA) medicine names. The research team uses those judgments to evaluate candidate rankings.

## Which site should I open?

| Task | Site | What to expect |
| --- | --- | --- |
| Review assigned pairs | [Reviewer sign-in](https://confusable-drugs.vercel.app/login.html) | Reviewers see names without model scores or ranks and record LASA, Not LASA, or Needs discussion. |
| Monitor the study | [Admin dashboard](https://confusable-drugs.vercel.app/admin-dashboard.html) | Authorized administrators track coverage, activity and interim agreement. This is the same application as reviewer sign-in. |
| Explore a pronunciation or compare two names | [Likoliko v3](https://likoliko-v3.vercel.app/) | The standalone prototype defaults to Cebuano in both tabs. Its source is maintained separately in `frenxpog1/likoliko-v3`. |
| Revisit the earlier prototype | [LITOK v2](https://litok-v2.vercel.app/) | The predecessor of Likoliko opens with all pronunciation profiles selected for word adaptation. |

## How this relates to thesis draft 0.9

- **Section 5.3.3** defines the Cebuano sound-alike composite as equal shares of adjusted ALINE, Cebuano Editex, character-syllable shape and stress. If stress is undefined, the other three share the weight equally. Likoliko combines an ALINE-style score with BI-SIM and normalized edit similarity. Its displayed score cannot reproduce the thesis composite.
- **Section 5.4 and Appendix B, Screen 12** describe a shared queue of 20,000 pairs for three reviewers. A complete queue has 60,000 judgments. Count a pair as fully reviewed only after all three experts have rated it. Live progress changes over time. Record the cohort, model version and export date when reporting results.
- **Appendix B, Screen 9** describes a pronunciation lab in the broader research workspace. The public validation build packages a limited set of screens. Keep research scores and private review exports out of the public build.

## Run and check the portal

Run `npm ci`, then `npm test` with Node.js and Python 3 available. Run `npm run build:validation` and serve the generated directory with `python3 -m http.server 8088 --directory dist`. Open [the local login page](http://localhost:8088/login.html). Use the public preview for a walkthrough without saving real judgments.

The admin dashboard first requests a server summary. If that function is missing, [the dashboard reader](viewer/modules/dashboard-data.js) loads active reviews in pages of 1,000 with up to three requests in flight. It reuses the initial count and refreshes changed records between full scans. An authorization failure stops the read. See [optional database summaries](scripts/sql/optional_portal_summaries.sql) for the server implementation. A frontend deployment alone does not install SQL functions.

## Philippine FDA data pipeline

The data pipeline includes a resumable product collector and a
separate PI/PIL pipeline for extracting sourced descriptions and indications.

## Active project

```text
scripts/
├── ph_fda_scraper.mjs
├── ph_fda_leaflet_extractor.py
├── build_canonical_database.py
├── build_lasa_candidates.py
└── filipino_phonetics.py

tests/
data/ph_fda/
PH_FDA_COLLECTION.md
```

The collector preserves original source values, stores normalized values
separately, records source links and retrieval dates, and sends uncertain or
conflicting records to review files. It never silently corrects drug names or
generates missing medical information.

Generate the canonical product/name database after collecting products:

```bash
.venv/bin/python scripts/build_canonical_database.py
```

This creates normalized CSV tables and `data/canonical/ph_drugs.sqlite`.

Generate algorithmic LASA candidates for review:

```bash
.venv/bin/python scripts/build_lasa_candidates.py
```

The LASA output is explicitly unverified. It compares unique generic and brand
names, excludes known brand/generic relationships for the same formulation,
and records standard and experimental Filipino-aware similarity scores. The
experimental pipeline creates controlled pronunciation paths, syllabifies
them, performs weighted phoneme alignment, and exposes every component of a
fixed-weight ensemble. Base-identical strength/version-number variants receive
an explicit ranking penalty and remain available in the full screening data.
The weights are not trained, calibrated, or clinically validated and are used
only to order candidates for review.

## Open the local review dashboard

```bash
npm run viewer:data
npm run viewer
```

Then open `http://localhost:8088`. The dashboard shows the ranked LASA review
queue and probable source spelling variants. Open a candidate to compare its
linked generic formulations, PH FDA registration numbers, strengths, and expiry
dates. It is a review workspace, not a clinical warning system.

The review taxonomy separates potential LASA pairs, probable source spelling
errors, and normalization duplicates. Verified LASA and false-positive labels
are reserved for documented human review and are never assigned automatically.

See [PH_FDA_COLLECTION.md](PH_FDA_COLLECTION.md) for installation, collection,
resume, and leaflet-extraction instructions.

## Legacy project

The previous US/openFDA web application, generated JavaScript databases, CSV
exports, algorithms, and tests are archived under `legacy/`. They are retained
for reference only and are not inputs to the Philippine FDA pipeline.

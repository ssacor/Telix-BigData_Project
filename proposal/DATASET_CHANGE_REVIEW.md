# Dataset Change Review — TELIX (CCS3309)

**Purpose:** record what changed in our dataset, why it matters, and the exact steps to fix it without
rework or an argument in the group.

**Prepared:** 2026-12-25 · **Reviewed by:** Shalitha Sachithra (Leader) · **Status:** ✅ decided

---

## 0. Decision record (2026-12-25)

| Question | Answer | Consequence |
|---|---|---|
| Has the proposal been submitted / approved with the Q3 2026 wording? | **No — not submitted yet** | 🟢 This is *not* a scope change. There is no amendment to request; the proposal simply has to be finished describing the dataset we actually have. **§9's lecturer email is not needed** — the lecturer has not approved the old wording. |
| Which dataset is the master dataset? | **Expanded — 2019 Q1 – 2026 Q3, 771,347 rows** | `dataset/README.md` is correct as written. The Q3 2026 mobile extract becomes a *documented subset*, not the project dataset. |
| Make the repo edits now? | **Not yet — discuss with the group first** | §7 is a to-do list, not something already applied. The only files added so far are this review and the proposal draft PDF. |

**Do this before submitting the proposal:** apply the §7-A rows to Section 6, delete every mention of
"17,796 tiles / CSV / Q3 2026 only" from the proposal, and mention both network types in Section 5. Once that
is done the proposal and the repository agree, and the amendment email in §9 can be deleted.

**Also note:** the guide says do not start building before approval (Week 4). The data-extraction stage is
already built — that is low-risk groundwork, but keep the ML models and dashboard behind the approval line so
you are not presenting work the lecturer has not sanctioned.

---

## 1. Short answer (what you should do)

1. **Do not revert, and do not argue about it in the repo.** The new dataset is a *superset* of the one in
   the proposal, and it is arithmetically verified — it is an upgrade, not a corrupted swap.
2. **Reconcile the paperwork, not the data.** Our *objective* (network quality analytics for Sri Lanka) is
   unchanged; only the **Dataset Description** section of the proposal is now out of date.
3. **Get the amendment in writing** — one short message to the lecturer saying the dataset scope expanded from
   "Q3 2026, mobile only, ~17,796 tiles" to "2019 Q1 – 2026 Q3, mobile + fixed, 771,347 tiles". The guide
   (p. 6) says a topic cannot be changed without approval, so this email protects all three of you.
4. **Prove the approved scope is still reproducible.** Filter the new dataset back to
   `network_type = 'mobile' AND year = 2026 AND quarter = 3` and assert the row count. Then *nothing was lost* —
   you can always show the approved Q3 2026 view, and the bigger data is a bonus.
5. **Make the dataset versioned** so it can never silently change again (`dataset/README.md` data contract,
   sha256, PR-only changes).

---

## 2. What the evidence actually shows

| When | Artefact | Author | Dataset it states |
|---|---|---|---|
| Planning stage | `CCS3309_Project_Guide_Idea3.pdf` | group | Q3 2026 · mobile · CSV · 17,796 tiles · 8 columns |
| Deliverable 01 | `CCS3309_Project_Proposal_TELIX_v1.pdf` (now in `proposal/`) | group | Q3 2026 · mobile · CSV · "approx. 17,796 tiles" · 8 columns |
| **2026-12-24 19:22 (+0530)** | repo commit `e5db1fd` — *"Update README.md"* | **Buddhisha Wijerathne** | **2019 Q1 – 2026 Q3 · mobile + fixed · CSV + Parquet · 771,347 rows** |

Two findings that change how you should react:

**a) There is nothing in git to revert to.** `e5db1fd` is the repository's **first and only commit**, and it
added all 13 files at once. The summary says "Update README.md" but the commit also introduced
`dataset/README.md`, the 37-cell extraction notebook and `requirements.txt`. So the swap happened *outside*
git (in Drive / Colab) before the repo existed — `git revert` / `git checkout` cannot bring the old state
back. Any recovery has to come from the PDFs, the Drive folder, or the manifest.

**b) The new dataset checks out arithmetically.** I verified the numbers instead of assuming:

| Check | Expected | Repo says | Result |
|---|---|---|---|
| Files = 7 full years × 8 + 2026 Q1–Q3 × 2 | 62 | 62 | ✅ |
| 414,129 fixed + 357,218 mobile | 771,347 | 771,347 | ✅ |
| Columns in notebook output | 11 | 11 | ✅ (`quadkey, lon, lat, avg_d_kbps, avg_u_kbps, avg_lat_ms, tests, devices, network_type, year, quarter`) |
| 2019 Q1 → 2026 Q3 as quarters | 31 | 31 | ✅ |
| No duplicates / no nulls | 0 / 0 | 0 / 0 | ✅ (notebook asserts `total == 771347`, `duplicates == 0`, `batches == 62`) |
| Next-quarter pairs | 103,207 | 103,207 | ✅ (asserted) |

The extraction notebook also asserts every batch against `source_manifest.csv` (row count, file size, ETag)
before saving, which is genuinely good engineering. **This was a deliberate re-scope, not a careless edit** —
treat it that way and the conversation stays friendly.

---

## 3. Why "just change it back" is the wrong move

| If you revert to Q3 2026 only | Consequence |
|---|---|
| 17,796 rows ≈ **2–3 MB CSV** | Does not look like Big Data. A marker can say PySpark and Hive are decorative — pandas would do. The guidelines ask for a Big Data technology with a **meaningful role**. |
| One single quarter | No time dimension, so no temporal validation, no "does last quarter predict next quarter?" story. |
| 8 columns | No `year` / `quarter` / `network_type` to partition Hive by — partitioning and Parquet-vs-CSV benchmarking (which our README promises) mostly disappear. |
| Data already processed | Rework: they already ran 62 batches / 15.68 GB through PySpark. Throwing that away costs the group its biggest technical achievement. |

Meanwhile the expansion is exactly what the proposal's own objectives (clean with PySpark, store in Hive, EDA,
regression, classification, dashboard) were going to need anyway. **The objectives did not change. The
volume did.**

---

## 4. The real risks (ranked)

| # | Risk | Severity | Fix |
|---|---|---|---|
| 1 | **Implementation ≠ approved proposal.** Proposal §6 says Q3 2026 / 17,796 / CSV. If a marker opens the repo and sees 771,347 / Parquet, you look like you changed scope without approval. | 🔴 High | Written amendment + updated proposal §6 (§7 below) |
| 2 | **Two members building on different data.** One dashboard built on 17,796 tiles, one model trained on 771,347 → numbers in the report contradict each other. | 🔴 High | Data contract (§8) + one master dataset |
| 3 | **Silent changes again.** `main` is documented as protected but clearly is not — a member committed everything straight to `main`, and the branches `shalitha`, `buddhisha`, `omaya`, `development` **do not exist on `origin`**. | 🟠 Medium | Create the branches, protect `main`, PR-only for `dataset/` |
| 4 | **Proposal not in the repo** (`proposal/` held only `.gitkeep`) | 🟠 Medium | Fixed now — `proposal/CCS3309_Project_Proposal_TELIX_v1.pdf` |
| 5 | **Demo mismatch:** guide says an HTML k-NN demo `network_coverage_demo.html` is "already built"; proposal/README say Streamlit. Neither is in the repo. | 🟡 Low | Decide Streamlit (per proposal) and say so in the report |

---

## 5. Options

| | **A — Enforce the approved scope** | **B — Adopt the expanded dataset (recommended)** | **C — Do nothing** |
|---|---|---|---|
| Dataset | Q3 2026, mobile, ~17,796 tiles | 2019 Q1 – 2026 Q3, mobile + fixed, 771,347 | whatever each member has |
| Lecturer approval | none needed | one short email (amendment) | none |
| Big Data justification | weak (~3 MB) | strong (62 files, 15.68 GB, 301M rows scanned) | — |
| ML story | cross-sectional speed prediction | cross-sectional **and** next-quarter prediction | inconsistent |
| Rework | rebuild extraction + notebooks | none | none *today*, expensive later |
| Team friction | high (discards a member's work) | low (their work becomes the master) | high (silent, grows) |
| Marker risk | "big data is decorative" | low | high (numbers disagree) |
| **Recommendation** | fallback only | ✅ **do this** | never |

**Middle path inside B:** the expanded dataset is a *superset*, so the approved Q3 2026 scope stays
reproducible as a documented **view** (`network_type='mobile' AND year=2026 AND quarter=3`). That means you
are not *replacing* the approved dataset — you are *adding* to it. Say exactly that to the lecturer; it is
true and it is the least risky framing.

---

## 6. Action plan

| Step | Who | When | Action |
|---|---|---|---|
| 0 | Leader | today | Message the group: *"Dataset is frozen until we confirm the scope with the lecturer — nobody changes `dataset/` or Drive until then."* |
| 1 | Leader | today | Decide one question: **has the proposal been submitted/approved with the Q3 2026 wording?** If it has *not* been submitted yet, skip the amendment — simply update §6 before submitting. That is the cheapest possible fix. |
| 2 | Buddhisha | 1 day | Confirm what changed and why; confirm `source_manifest.csv` + `geoboundaries_LKA_ADM0.geojson` are still in the `TELIX` Drive folder; share the sha256 of the exported CSV. |
| 3 | Omaya | 1 day | Independently verify: re-run the count asserts (§8) on a fresh Colab session — never trust one person's run for a deliverable. |
| 4 | Leader | this week | Send the amendment email (template in §9) and paste the reply into `proposal/`. |
| 5 | Leader | after reply | Update proposal §6 / §5 / §9 (§7), re-export the PDF as v2, keep v1 in the repo for history. |
| 6 | All | ongoing | PR from `buddhisha`/`shalitha`/`omaya` → `development` → `main`; protect `main`; `dataset/` changes need a second member's approval. |

---

## 7. Exact edits so the documents agree

### A. Proposal — Section 6 "Dataset Information" (replace the table rows)

| Description | v1 (current, outdated) | v2 (correct now) |
|---|---|---|
| Data Period | Q3 2026 | **2019 Q1 – 2026 Q3 (31 quarters)** |
| Network Type | Mobile / Cellular | **Mobile and fixed broadband** |
| Number of Records | Approximately 17,796 geographical tiles | **771,347 tile records (414,129 fixed, 357,218 mobile)** |
| File Format | CSV | **CSV and partitioned Parquet (partitioned by network type / year / quarter)** |
| *(add row)* Source processed | — | **301,440,856 records across 62 files (15.68 GB)** |
| *(add row)* Area filter | — | **Tile centres inside the geoBoundaries Sri Lanka ADM0 boundary (PySpark + Shapely)** |

Add one sentence under the table:

> The dataset period was expanded from a single quarter (Q3 2026) to the full 2019 Q1 – 2026 Q3 history so
> that the project can demonstrate batch processing and partitioned storage on a genuinely large input
> (62 files, 301,440,856 source records) and can validate predictions across time. The single-quarter
> Q3 2026 mobile extract remains available as a validated subset of this dataset.

Also add to §9 as an **optional** task (so it is not "out of scope" work):

> 9.3 *Optional* — Next-quarter prediction: use quarter *t* to predict quarter *t+1* speed and category,
> evaluated on the 103,207 consecutive-quarter pairs with ≥ 5 tests and ≥ 2 devices in both quarters.

### B. README / repo fixes (small, but a marker will notice)

| Where | Problem | Fix |
|---|---|---|
| `README.md:200` | Link `[01_Ookla_PySpark_Extraction.ipynb](notebooks/01_Ookla_PySpark_Extraction.ipynb)` — the notebook lives in `dataset/`, so the link is broken | change to `dataset/01_Ookla_PySpark_Extraction.ipynb` |
| `README.md:94, 112` | `models/` is in the tree and described, but the folder does not exist (and `.gitignore` ignores `models/`) | either create it with `.gitkeep` and drop the ignore line, or remove it from the tree and say models are saved to Drive |
| `README.md` branch table | `shalitha`, `buddhisha`, `omaya`, `development` do not exist on `origin` (only `main`) | create the branches, or mark the table as "planned" |
| `README.md` "Additional analysis" 3–5 | hotspot clustering / GBT are beyond the proposal | mark as *(optional bonus, if time permits)* — the proposal already calls K-Means optional |
| `dataset/README.md` | says "Group 09" — confirm the official group number with the lecturer and use it everywhere | fix if wrong |
| `proposal/` | approved proposal was not in the repo | added: `CCS3309_Project_Proposal_TELIX_v1.pdf` |

---

## 8. Data contract — paste this into `dataset/README.md`

Nobody can silently swap the dataset again if the counts are written down and asserted in code.

```
Network types        : mobile, fixed
Quarters             : 2019 Q1 – 2026 Q3 (31 per network type)
Source files         : 62
Source records       : 301,440,856
Source size          : 15.68 GB
Sri Lanka records    : 771,347   (fixed 414,129 / mobile 357,218)
Columns              : 11
Nulls / duplicates   : 0 / 0
Next-quarter pairs   : 103,207  (tests >= 5 and devices >= 2 in both quarters)
Approved v1 subset   : mobile, 2026 Q3  (expect approx. 17,796 rows)
```

Guard cell to add to the notebook (and to any EDA notebook that loads the data):

```python
final_df = spark.read.parquet(output_path)

total = final_df.count()
dups  = total - final_df.select("network_type","year","quarter","quadkey").distinct().count()

# --- data contract: a failure here means someone changed the dataset ---
assert total == 771347, f"dataset changed: {total} rows (expected 771347)"
assert dups == 0, f"duplicate keys: {dups}"
assert len(final_df.columns) == 11
final_df.groupBy("network_type").count().orderBy("network_type").show()
# fixed 414129 / mobile 357218

# --- approved v1 scope must stay reproducible ---
v1 = final_df.filter(
    (F.col("network_type") == "mobile") &
    (F.col("year") == 2026) & (F.col("quarter") == 3)
)
print("approved v1 subset rows:", v1.count())   # expect approx. 17,796
```

Checksum to record after re-exporting the CSV:

```bash
sha256sum Ookla_Sri_Lanka_Full.csv   # paste the hash into dataset/README.md
```

---

## 9. Ready-to-send messages

### To Buddhisha (peer-to-peer — assume good faith)

> Hi Buddhisha, I went through the repo properly. The dataset in `dataset/` is now the full
> 2019 Q1 – 2026 Q3 extract — 771,347 tiles, 62 files, mobile + fixed — while our draft proposal still says
> Q3 2026, mobile only, about 17,796 tiles. I checked your numbers and they're consistent (62 batches,
> 414,129 + 357,218 = 771,347, 0 duplicates), so I'm taking the expanded dataset as the master dataset —
> nothing to undo.
>
> My plan is: keep your dataset as the master, document the Q3 2026 mobile extract as a validated subset,
> and fix the draft proposal (it isn't submitted yet) so it describes this dataset. Can you (a) confirm the
> Drive folder has the same version, (b) send me the sha256 of the CSV, and (c) can Omaya re-run the count
> asserts on a clean Colab session so we have two independent confirmations? Also, from now on let's put
> changes to `dataset/` in a PR rather than straight to `main` so this doesn't happen quietly again.

### To the lecturer (amendment request — **not needed** in your case, since nothing was approved yet)

> ⚠️ Only use this if it turns out the Q3 2026 proposal *was* already submitted/approved. Otherwise skip it —
> just submit the corrected proposal.

> **Subject:** CCS3309 Big Data — TELIX project, dataset scope amendment (dataset expanded, aims unchanged)
>
> Dear Sir/Madam,
>
> We are the TELIX group (Shalitha Sachithra CIT-24-01-0084, Buddhisha Wijerathne CIT-24-01-0118,
> Omaya Nayagara CIT-24-01-0373). Our approved proposal describes the Ookla Speedtest Open Data for
> Sri Lanka for **Q3 2026, mobile only (approximately 17,796 tiles, CSV)**.
>
> While setting up the storage and processing stage we extended the extract to the **full available history,
> 2019 Q1 – 2026 Q3, for both mobile and fixed broadband**. Using PySpark and Shapely we processed all
> **62 source files (301,440,856 records, 15.68 GB)** and retained the **771,347 tile records** whose centres
> fall inside the geoBoundaries Sri Lanka boundary (414,129 fixed, 357,218 mobile; no duplicate keys and no
> missing values).
>
> We would like to confirm that this is acceptable. We consider it an expansion of the **data scope only**:
> the project title, problem statement and all eight objectives are unchanged, and the two core ML tasks
> (download-speed regression and Good/Fair/Poor classification) are unchanged. The reason for the extension
> is that the single-quarter extract is small enough to be processed with ordinary tools, whereas the full
> history gives PySpark and Hive a genuine role (batch processing, partitioned Parquet, SQL analysis) and
> makes the dataset description in the report a defensible Big Data workload. The approved Q3 2026 mobile
> extract is retained as a validated subset of the new dataset, so the original scope remains reproducible.
>
> If the expansion is not acceptable, we will restrict the project to the approved Q3 2026 mobile extract —
> please let us know and we will proceed accordingly. We have made no other changes to the approved scope.
>
> Thank you,
> Shalitha Sachithra (Group Leader) — on behalf of the group

### Group decision record (paste into the group chat once decided)

> **Decision (date):** master dataset = Ookla Sri Lanka 2019 Q1 – 2026 Q3, 771,347 rows, 11 columns
> (sha256: …). Approved v1 subset = mobile / 2026 / Q3. Lecturer reply: (approved / pending / declined).
> Owner of `dataset/`: Buddhisha. Changes to `dataset/` only via PR with one other member's approval.

---

## 10. If the lecturer says no

Nothing is lost — filter, don't rebuild:

```python
v1 = (spark.read.parquet(output_path)
      .filter((F.col("network_type") == "mobile") &
              (F.col("year") == 2026) & (F.col("quarter") == 3)))
v1.coalesce(1).write.option("header", True).csv(".../sri_lanka_ookla_mobile_2026Q3.csv")
# then apply the original 8-column schema from the proposal
```

Then continue exactly as the proposal describes (8 columns, CSV, Streamlit dashboard), and keep the full
history on Drive as "processed during the storage stage" — it still demonstrates the Big Data work even if
the models only use the approved subset.

---

## 11. Open questions to confirm before you build

1. Has the proposal already been **submitted / approved** with the Q3 2026 wording? (determines whether §9's
   email is an amendment or simply an edit)
2. Is **2026 Q3** the latest quarter actually published by Ookla, or was the period assumed? Check
   `source_manifest.csv` against the AWS registry.
3. Does the **Drive folder** linked in `dataset/README.md` contain the 771,347-row version or an older one?
4. Does the group actually have a **`development` branch workflow**, or is everyone on `main`? (Right now:
   only `main` exists on `origin`.)

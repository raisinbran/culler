# Facet vs. Photo Curator

[Overview](README.md) · [Software comparison](options.md) · [Custom option](proposal.md)

**Question:** Which program finds the most bytes worth discarding per minute of human review while protecting favorite shots? This is a proposed experiment. No results are available yet.

## 1. Prepare 500–1,000 RAW captures

Aim for 800. Copy complete sequences across different days, cameras, lighting and ISO settings. Preserve names, timestamps, folders, JPEG companions and sidecars. Count each capture once. Assign overlapping examples to one row.

| Primary case | Target | Failure to watch for |
|---|---:|---|
| Bursts and repeated subjects | 350 | Missed peers or a soft winner |
| Architecture and landscapes | 150 | Lost fine detail or distinct framing |
| People, animals and motion | 100 | Closed eyes or loss of the best moment |
| Unique frames and scene changes | 100 | Unrelated scenes merged |
| Brackets, panoramas, focus stacks and paired files | 100 | Incomplete sets or separated companions |

Before seeing recommendations, time a manual pass through 40–60 representative groups. Record group boundaries, the favorite and any second acceptable winner. Separately flag every required keeper, unique moment and protected sequence. Inspect close calls at 100% with the same RAW renderer. Reserve ten groups for optional tuning and keep the rest independent for evaluation.

## 2. Protect the files

- Verify a separate backup. Use independent copies, never hard links. Disconnect or exclude the master archive.
- Save a sorted manifest of relative paths, byte sizes and SHA-256 hashes outside the sample. Include sidecars. Record total files and bytes.
- Restrict the input folder to read-only access where possible. Keep caches, models, databases and notes elsewhere. Disable sync, metadata writes, trash and automatic actions.
- Test a few copied frames first. Stop if the application needs write access to originals. Use preview only. Never confirm moves, exports, deletion or rating writes.
- After **each** application, close it and regenerate the manifest. Investigate any added, missing, renamed or changed file before continuing. Never count a skipped RAW as a keeper.

## 3. Install and run

Use the same computer, drive and power mode. Record OS, CPU, GPU, RAM, storage type, camera formats, release versions and settings. Run one application at a time. Complete downloads before timing. On heat-sensitive machines, monitor the small trial first and stop on thermal warnings.

1. [Photo Curator installation](https://github.com/kotyzap/Photo-Curator#install). Extract the Windows offline ZIP and run `Start Photo Curator.bat`, or use `Start Photo Curator.command` from the Apple Silicon package. Open [the local interface](http://127.0.0.1:5014). Select the copy. In God Mode record blur, duplicate and ranking decisions separately. A low global rank alone is insufficient grounds for rejection.
2. [Facet installation](https://github.com/ncoevoet/facet#readme). Follow the release instructions for Docker Desktop with WSL2 on Windows or native `install.sh` with Git, Python and the specified Node version on macOS. Budget roughly 5–20 GB for models depending on profile and verify actual requirements. Mount only the sample read-only, score it and inspect burst and similar groups in Auto-cull Preview. Keep deletion disabled and stop before applying changes.

Start with defaults and fresh application indexes. Time from starting analysis until all recommendations are ready. Repeat unchanged for a cached scan. If tuning, allow one short pass per tool on the reserved groups only. Record changes, freeze settings and report default and tuned results separately.

## 4. Record results

Copy this sheet locally for each pass. Record counts with percentages. Review every proposed rejection against its surviving peer. Time review on the same groups as the manual baseline, alternating which tool is reviewed first across groups. Record full-sample review time separately.

| Measure | Facet | Photo Curator |
|---|---|---|
| RAWs analyzed / expected, skips and errors | — | — |
| Top choice matches an acceptable winner / evaluated groups | — | — |
| Required keepers retained / all required keepers | — | — |
| Exact groups / reference groups, splits and false merges | — | — |
| Unique or protected frames proposed for rejection | — | — |
| Proposed rejects, approved rejects, unnecessary keeps | — | — |
| Approved GB / total sample GB | — | — |
| Setup minutes, first scan minutes, cached minutes | — | — |
| Peak RAM and GPU memory, model and cache GB | — | — |
| Manual vs assisted minutes on matched groups | — | — |
| Total review minutes and approved GB per minute | — | — |
| Manifest differences, crashes, restart behavior | — | — |

Count a missed group as a missed top choice. Count unnecessary keeps where a manually identified weaker peer survives. Deduplicate file paths across stages. Count only approved files with a verified retained alternative toward savings. Use Task Manager or Activity Monitor and include container overhead. Mark unavailable readings explicitly.

First-scan minutes per 1,000 = elapsed minutes × 1,000 / RAW count. Multiply by target RAW count / 1,000 for a rough projection. If only volume is known, multiply elapsed minutes by 400 or 2,000 divided by sample GB. File size, cache, heat and index growth can change throughput. Report human review separately.

## 5. Decide

Proposed gates for a larger **review-only** trial are unchanged files, no unexplained skips, zero protected or unique rejects, at least 95% keeper retention, at least 25% of sample bytes approved for removal and faster review than manual selection. Low redundancy may explain low savings. Never lower safety standards to reach a storage target.

The initial comparison priorities were keeper selection (35%), grouping (25%), unsafe suggestions (20%), performance (10%) and usability (10%). Safety failures disqualify a tool regardless of weight. Among qualifying tools favor more approved GB per review minute, breaking ties with top-choice accuracy.

Repeat on a previously unseen full shooting day before expanding. A small clean sample cannot justify unattended deletion. If both fail, retain manual review and identify the failure pattern before developing software.

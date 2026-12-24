# When to build a local culling tool

[Overview](README.md) · [Benchmark](benchmark.md)

**Status:** Conditional proposal for Windows and macOS. Build only after documenting a repeatable failure in the existing tools.

| Observed problem | Smallest useful response |
|---|---|
| Good choices but slow review | Add a comparison view or plugin consuming supported local exports. |
| Incorrect groups | Test capture-time windows plus visual similarity against split and merged groups. |
| Good groups but weak winners | Re-rank within each group using subject-specific measures and preference feedback. |
| Unsafe file handling | Isolate analysis behind a read-only interface. Keep decisions in a separate database. |
| Slow scans or excessive disk use | Measure decoding, inference and indexing separately before replacing components. |

## Proposed first version

1. Index existing folders in place. Use a local database, resumable batches, bounded thumbnail cache and configurable worker limits. Flag unreadable files and missing metadata for review.
2. Link RAW, JPEG and sidecar companions. Protect brackets, panoramas and focus stacks. Keep singletons and uncertain sequences by default.
3. Find peers by capture time and visual content. Allow manual split and merge. Compare subject focus, motion, exposure, composition, lighting, color, eyes and expressions where appropriate. Show why one frame ranks higher.
4. Offer synchronized zoom, rapid switching, adjustable strictness and multiple keepers. Confirm close calls with RAW detail. Provide Keep, Review and Reject candidate states with undo.
5. Show proposed GB by group and export a decision list only. Keep file operations outside the first version. A later quarantine feature would need explicit approval, conflict handling, change detection, interruption recovery and a tested restore path.

Evaluate reuse of [Facet](https://github.com/ncoevoet/facet) before writing a new engine. Check the exact release license, dependencies and separate model-weight rights. Keep the engine independent of any portfolio publisher. A future integration could consume approved selections without access to rejects.

## Personalization and cost

Collect optional A/B decisions locally and compare learned preferences against default scoring on unseen trips. Track whether a preference for one subject type hurts another. Keep a reset option and require measurable improvement before enabling personalization by default.

Use conversational assistance for research, specifications, draft logic and test design. Reserve limited Codex time for integration and difficult repository changes, and Claude Code time for targeted independent checks or device work when available. Run inference on local hardware. No paid API or additional subscription is assumed. Revisit development cost only after measuring the time saved and storage recoverable.

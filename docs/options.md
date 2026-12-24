# Free culling options

[Overview](README.md) · [Test plan](benchmark.md)

The shortlist favors repeated local use on Windows and macOS with no payment, launch quota or weekly pruning allowance. The comparisons below describe published capabilities and expected tradeoffs. Actual accuracy, speed and compatibility with each camera remain open.

| Candidate and source | Why try it | What to check |
|---|---|---|
| [Facet](https://github.com/ncoevoet/facet) | Open source. Groups bursts and visually similar shots, scores subject sharpness, exposure, faces and composition, and supports pairwise preference feedback. First choice for customization. | More setup and model storage. Check whether it selects the right subject category and protects brackets and panoramas. Test similar scenes several minutes apart. |
| [Photo Curator](https://github.com/kotyzap/Photo-Curator) | Open source. Locally filters blur, chooses sharp duplicate representatives and ranks survivors. Simplest first experiment. | Early blur filtering can exclude the best moment before ranking. Embedded JPEG previews can hide differences in RAW detail. Inspect every stage. |
| [digiKam](https://docs.digikam.org/en/) | Free library manager with similarity search, Image Quality Scanner and Light Table comparison. | Individual quality labels still leave the work of choosing a winner within each sequence. Good manual fallback. |
| [Seula](https://seula.app/) | Free personal use on Mac. Burst grouping, focus peaking and rapid comparison help resolve close calls. | Manual keeper selection. No Windows workflow assumed. |
| [Selekt](https://selekt.photos/) | Unlimited basic imports, culling and export. Free account offers local scoring and grouping. | Optional cloud analysis covers 100 photos per month. Verify destination behavior on a tiny folder first. Copying a full archive could require another 2 TB. |
| [XnView MP](https://www.xnview.com/en/xnviewmp/) | Free personal use. Visual similarity and synchronized comparison of up to four images. | Useful as a manual baseline. No automatic peer winner assumed. |

## Commercial alternatives

Earlier screening flagged a 30-day trial for [Aftershoot](https://aftershoot.com/), a four-project allowance for [FilterPixel](https://filterpixel.com/) and conflicting information about free Select access for [Narrative](https://narrative.so/). These are historical leads. Recheck current terms before relying on them. Reconsider if the core workflow is unrestricted for long enough to process the backlog and future imports.

## What could change the recommendation?

A sharp background can outscore an expressive face. A technically imperfect frame can be the only one with the subject in the right position. An anecdotal report about category selection on a large event collection motivates testing mixed subjects, but supplies no accuracy estimate. Compare actual decisions on the same sequences. If neither tool reliably distinguishes alternatives, use manual comparison on those groups.

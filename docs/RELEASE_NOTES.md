# SafeSpace — Final Release Notes (`capstone-final`)

Final archival release of Safe Space, Texas A&M University CSCE 482 Senior Capstone, Fall 2026.
Team: Layla Donia · Kloie Kim · Bhavana Venkatesh · Caiti McInerny. Instructor: Dr. Tracy Hammond. TA: Fatemeh Mirhoasseini. Sponsor: Dr. Nadim Adi.

This release adds no new features. It records the final state of the project as presented, with complete documentation. Full project documentation is in the [README](../README.md), and the final capstone report is [docs/SafeSpace-Final-Report.pdf](SafeSpace-Final-Report.pdf).

## Release notes

### What the final system does

- SafeSpace is a native iPhone app (SwiftUI, iOS 17.6+) where a user creates rooms, takes or chooses a room photo, and receives an on-device color assessment; there is no server, account or network connection.
- The app extracts up to eight representative colors (k-means++ in OKLab) and shows each as a named swatch with its share of analyzed pixels, plus plain-language findings with their limitations shown next to them.
- The user draws boxes on two areas of the photo (e.g. wall and floor) and the app reports their CIEDE2000 color difference (ΔE) with a band label from "Imperceptible" to "Very high".
- Before analysis, the app checks photo quality (too dark, overexposed, blurry, low resolution) without blocking, detects and blurs faces and people with Apple Vision and excludes them from all color statistics; assessments are saved only on the iPhone, can be reopened without re-analysis, deleted after confirmation, or exported as `assessment.json`.

### What was evaluated or validated

- In a within-subjects user study with 20 non-expert participants (19 complete pairs) comparing the app with looking at a room photo unaided, Safe Space raised mean self-reported confidence from 74% to 88% (higher for 15 of 19; Wilcoxon p ≈ 0.014) and was preferred by 17 of 19 survey respondents, but roughly doubled task time (median 150 s vs. 65 s; slower for 16 of 19). Answers were not scored against a key, so accuracy was not measured. Evidence: `docs/SafeSpace-Final-Report.pdf`, Section 14.1; README §11.
- The automated test suite of 134 XCTest cases passed with 0 failures and 2 opt-in tests skipped on 2026-11-30 (macOS 26.7, Swift 6.3.3); it reproduces all 34 published Sharma et al. CIEDE2000 test pairs within 0.0001 and matches an independent Python color-conversion reference within 0.000001. Evidence: `Tests/SafeSpaceCoreTests/`, `reference/`.
- A palette method comparison on 10 images from the 54-photo licensed dataset found lower color error for k-means++ than median cut on all 10 images, with median cut about 1.5–2× faster and both methods identical across repeated same-seed runs. Evidence: `docs/Palette/palette-comparison-results/`, `Datasets/room-photos/manifest.csv`.

### What was demonstrated publicly

- The team gave a final slide presentation of the project.
- The project was presented on a poster at the capstone showcase.
- The team recorded a demo video of the app.

### Known limitations and tradeoffs

- The study showed higher confidence without measured accuracy, a slower workflow than looking by eye, and three interface problems: raw OKLCh values and technical messages on the result screen, unclear navigation for repeating a two-area comparison, and imprecise box drawing with no zoom.
- Lighting robustness, quality-check agreement, anonymization recall and on-device latency were not evaluated; measured colors describe pixels in one photo rather than physical surfaces, and face/person detection can miss people.

### Project scope

- Safe Space intentionally does not include the configurable low-stimulation profile (deferred), handrail detection, automatic segmentation, a combined multi-photo palette, coordinator features, a server or accounts, App Store release, testing with people with dementia, or any diagnostic, safety-certification, lux or LRV claims.

---

## Contribution snapshot

Output of `git shortlog -sne` on `main` at this release, covering the full semester (first commit 2026-10-05, last commit 2026-11-30). Email addresses are omitted here; the Canvas submission contains the full output.

```
    25	cai-mci
    14	KloieK
    13	layladonia
    12	layladonia1
     8	cai-mci
     5	Kloie Kim
     3	Bhavana Venkatesh
     2	bhavana venkatesh
```

Grouped by person (each member committed from more than one name or email). Several pull requests were squash-merged, which turns a branch's commits into one commit on `main`, so the all-branches column (`git shortlog -sn --all`) is also shown:

| Member | Git names | `main` | `main`, excl. merges | All branches | All branches, excl. merges |
|---|---|---|---|---|---|
| Caiti McInerny | `cai-mci` | 33 | 23 | 33 | 23 |
| Layla Donia | `layladonia`, `layladonia1` | 25 | 16 | 32 | 23 |
| Kloie Kim | `KloieK`, `Kloie Kim` | 19 | 16 | 31 | 24 |
| Bhavana Venkatesh | `Bhavana Venkatesh`, `bhavana venkatesh` | 5 | 2 | 6 | 3 |
| **Total** | | **82** | **57** | **102** | **73** |

Commit counts do not measure effort on their own: pull-request review, design, testing on devices, the usability materials and presentation work are not reflected in them. Main contributions per member are listed in the [README](../README.md#14-team-and-contributions).

## Archive

A ZIP of this tagged release (GitHub's **Source code (zip)** on the release page) was uploaded to the course's shared Google Drive folder *Final Deliverables / GitHub Zip*. The ZIP matches the `capstone-final` tag; full commit history remains on GitHub.

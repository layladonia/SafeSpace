# SafeSpace

An iPhone app that analyzes a room photo on the device and gives a plain-language description of its color environment, for people who maintain rooms for others with sensory sensitivities.

Texas A&M University, CSCE 482 Senior Capstone, Fall 2026 (Hammond section).

**Team:** Layla Donia · Kloie Kim · Bhavana Venkatesh · Caiti McInerny
**Instructor:** Dr. Tracy Hammond · **TA:** Fatemeh Mirhoasseini · **Sponsor:** Dr. Nadim Adi

**Final release:** `capstone-final` (see [docs/RELEASE_NOTES.md](docs/RELEASE_NOTES.md))

> **Independent project.** SafeSpace contains only student-written code, public and open-source tools, and Apple's public developer frameworks. It uses no proprietary code, models, datasets, thresholds or credentials from any outside organization.
>
> **Not a safety rating.** SafeSpace measures and describes colors in a photo. It does not certify that a room is safe, accessible or suitable for any person or condition.

---

## Contents

1. [What SafeSpace does](#1-what-safespace-does)
2. [How an assessment works](#2-how-an-assessment-works)
3. [Architecture](#3-architecture)
4. [Repository layout](#4-repository-layout)
5. [Requirements](#5-requirements)
6. [Build and run the iPhone app](#6-build-and-run-the-iphone-app)
7. [Core library and tests](#7-core-library-and-tests)
8. [Command-line tool](#8-command-line-tool)
9. [Methods and parameters](#9-methods-and-parameters)
10. [Privacy and storage](#10-privacy-and-storage)
11. [Evaluation and evidence](#11-evaluation-and-evidence)
12. [Known limitations](#12-known-limitations)
13. [Out of scope](#13-out-of-scope)
14. [Team and contributions](#14-team-and-contributions)
15. [Release history](#15-release-history)
16. [Licenses and attribution](#16-licenses-and-attribution)

---

## 1. What SafeSpace does

| Feature | What the user sees |
|---|---|
| **Rooms and history** | Create rooms (e.g. "Living Room"), run assessments inside them, and reopen or delete saved assessments. |
| **Photo input** | Take a photo with the camera or choose one from the photo library (one photo per assessment). |
| **Color palette** | Up to eight representative color swatches, each with a color name and the share of analyzed pixels it covers. |
| **Plain-language findings** | Short sentences describing the largest color groups and small areas of strong color, with the limitations of each result shown next to it. |
| **Two-area color difference** | Draw a box on each of two areas (e.g. wall and floor). The app reports the CIEDE2000 color difference (ΔE) between them and a band label from "Imperceptible" to "Very high". |
| **Photo quality check** | Warnings for photos that are too dark, overexposed, blurry or very low resolution. Warnings never block analysis. |
| **Face and person hiding** | Faces and people are detected on the phone, blurred in the saved copy and left out of all color statistics. |
| **On-device storage** | Results are saved only on the iPhone, excluded from iCloud and device backups. A "Where it's saved" screen explains exactly what is kept. |
| **Export** | Any assessment can be exported as a JSON file (`assessment.json` v1) for inspection. |

Everything runs on the iPhone. There is no server, account or network connection.

## 2. How an assessment works

1. Open or create a room.
2. Tap **New assessment**, then take or choose a photo.
3. Tap **Analyze & Save**. On the phone, the app:
   1. loads the photo, applies its orientation and converts it to an sRGB working copy (Display P3 and Adobe RGB photos are converted);
   2. measures photo quality (brightness, clipping, blur, resolution);
   3. detects faces and people, blurs them and marks those pixels as ineligible;
   4. extracts the color palette from the remaining eligible pixels;
   5. writes findings and limitations.
4. Review the swatches, findings and any warnings.
5. Optionally tap **Compare two areas**, draw two boxes and read the color difference.
6. The assessment is saved automatically. Reopening it shows the stored results without re-running the analysis.

Each step is recorded as `completed`, `skipped` or `failed` with a reason, so a partial result is always labeled as partial.

## 3. Architecture

```
                      ┌──────────────────────── SafeSpaceCore (Swift package) ─────────────────────────┐
 iPhone app ─ photo ─▶ │ ImageLoader ─▶ QualityCheck ─▶ VisionAnonymizer ─▶ PaletteExtractor ─▶ Findings │ ─▶ AssessmentRecord
 safespace-cli ─ file ▶│                                     RegionContrast (on demand) ◀── two user boxes  │      (assessment.json v1)
                      │ AssessmentStore · FileAssessmentStore · AssessmentValidator · Codable models    │
                      └─────────────────────────────────────────────────────────────────────────────────┘
```

Design rules (full detail in [docs/api-contract.md](docs/api-contract.md)):

- **All analysis logic lives in `SafeSpaceCore`.** The iPhone app and the command-line tool are thin shells over the same entry point, `AssessmentPipeline.run`, so they produce the same results for the same image.
- **The app never computes a measurement.** It displays what is in an `AssessmentRecord` and passes user input (photo bytes, region boxes) to the core.
- **Measurements, wording and limitations are kept separate.** Numbers are stored in the record; sentences are generated from templates that cite the stored values.
- **Core uses Apple frameworks only** (Foundation, ImageIO, CoreGraphics, Core Image, Vision, Accelerate), plus the public-domain `stb_image` headers so the core and tests also build on non-Apple platforms.

## 4. Repository layout

```
App/
  Config/                     Shared signing settings; Local.xcconfig.example (per-developer template)
  SafeSpace/SafeSpace.xcodeproj
  SafeSpace/SafeSpace/
    App/                      App entry point, navigation router, theme
    Models/AppModel.swift     Rooms, assessments, calls into SafeSpaceCore
    Support/                  Camera picker, imported-photo handling
    Views/                    Splash, room list, room detail, new assessment, results,
                              region selection, two-area comparison, storage statement
Sources/
  SafeSpaceCore/              Analysis library (shared by app and CLI)
    AssessmentPipeline.swift  Pipeline entry point and options
    Imaging/                  Photo decoding, orientation, color-profile conversion
    Color/                    Color spaces, CIEDE2000, region contrast, eligibility mask
    Color/Palette/            k-means++ and median-cut palette extractors
    Quality/                  Brightness, clipping, blur and resolution checks
    Privacy/                  Vision face/person detection and blurring
    Findings/                 Plain-language findings and limitation templates
    Storage/                  assessment.json models, validation, on-disk store
  CStbImage/                  stb_image / stb_image_write (public domain) for portable decoding
  safespace-cli/              Command-line tool (analyze, validate, palette comparison)
Tests/SafeSpaceCoreTests/     XCTest suite and test images
reference/                    Independent Python color reference and Sharma CIEDE2000 test data
scripts/s1_baseline.py        Palette-stability baseline script (standard library only)
Datasets/room-photos/         Licensed room photo test set with manifest
docs/
  api-contract.md             Data contract: assessment.json v1, Swift API, storage, CLI
  Palette/                    Palette implementation notes and method-comparison results
  Privacy/                    Face/person anonymization design and JSON schema fragment
  SwiftUiShell/               App shell setup, signing and device-run guide
  Usability/                  Usability moderator guide, SUS form and SUS scoring sheet
  RELEASE_NOTES.md            Final release notes and contribution snapshot
  SafeSpace-Final-Report.pdf  Final capstone project report (design, user study, project management)
```

## 5. Requirements

| Item | Version used for the final release |
|---|---|
| macOS | 14 or later (final checks run on macOS 26.7) |
| Xcode / Swift | Xcode with Swift 5.9 or later (final checks used Swift 6.3.3) |
| iPhone | iOS 17.6 or later, or the iOS Simulator |
| Apple Account | A free Apple Account is enough to run on a personal iPhone |
| Python (optional) | Python 3.9+ for `reference/` and `scripts/` (standard library only) |

There are no third-party Swift package dependencies.

## 6. Build and run the iPhone app

1. Clone the repository:
   ```bash
   git clone https://github.com/layladonia/SafeSpace.git
   ```
2. Create your local signing file from the template and fill in your own Team ID and a unique suffix (e.g. your NetID). This file is git-ignored.
   ```bash
   cp App/Config/Local.xcconfig.example App/Config/Local.xcconfig
   ```
3. Open `App/SafeSpace/SafeSpace.xcodeproj` in Xcode.
4. Choose an iPhone simulator or a connected iPhone as the run destination and press **Run** (⌘R).

**Running on a physical iPhone:** add your Apple Account in Xcode → Settings → Accounts, turn on Developer Mode on the phone (Settings → Privacy & Security), and on first launch trust the developer profile (Settings → General → VPN & Device Management). Builds signed with a free account expire after 7 days; re-run from Xcode to renew. Full steps and the signing setup are in [docs/SwiftUiShell/README.md](docs/SwiftUiShell/README.md).

## 7. Core library and tests

From the repository root:

```bash
swift build
```

```bash
swift test
```

The suite contains 134 XCTest cases across 13 test files covering color conversion, CIEDE2000, palette extraction (both methods), image orientation, photo quality, region contrast, face/person masking, findings wording, record validation and on-disk storage. At the final release it ran with **0 failures and 2 skipped** (the skipped tests are opt-in live checks).

Python reference for color math (optional):

```bash
python3 -m unittest discover -s reference
```

(4 tests, all passing at the final release.)

## 8. Command-line tool

`safespace-cli` runs the same pipeline as the app on image files, for batch evaluation.

```bash
swift run -c release safespace-cli --help
```

| Command | Purpose |
|---|---|
| `analyze` | Run the pipeline on images and write `assessment.json` records plus summary CSVs (contract §7). |
| `validate <files…>` | Check that `assessment.json` files are valid v1 records. |
| `version` | Print the core version. |
| `--compare` | Development tool: compare k-means++ and median-cut palettes on a fixed image list. |

Reproduce the palette method comparison:

```bash
swift run -c release safespace-cli --compare Datasets/room-photos/images docs/Palette/palette-comparison-images.txt docs/Palette/palette-comparison-results
```

Exit codes: `0` success, `1` usage error, `2` an image failed to load or validate, `3` output directory not writable.

## 9. Methods and parameters

| Component | Method | Key parameters |
|---|---|---|
| Color handling | Decode → orientation → sRGB working copy; OKLab/OKLCh and CIELAB conversions | Display P3 and Adobe RGB (1998) inputs converted to sRGB |
| Palette | k-means++ clustering in OKLab (`kmeans_pp` v1); median cut retained as a deterministic alternative | 8 initial clusters, seed 482, ≤ 50 iterations, merge distance 0.04 OKLab |
| Color names | Rule-based naming from OKLCh lightness, chroma and hue | — |
| Two-area difference | Per-region median CIELAB color, then CIEDE2000 (`region_median_ciede2000` v1) | Each box needs ≥ 100 eligible pixels |
| ΔE bands | ≤ 1 Imperceptible · ≤ 5 Very low · ≤ 15 Moderate · ≤ 30 Clear · ≤ 60 High · > 60 Very high | — |
| Photo quality | Mean luminance, highlight/shadow clipping, Laplacian-variance blur, pixel count | Too-dark threshold 0.08 (calibrated on the dataset) |
| Privacy | Apple Vision face, full-body and upper-body rectangles | Box padding 10%, box blur radius 24 px |

Every parameter used for an assessment is stored inside its `assessment.json`, so results can be inspected and reproduced. Older assessments made with the earlier mean-based region method still open and are labeled as such.

## 10. Privacy and storage

- Analysis runs entirely on the iPhone. Nothing is uploaded.
- Faces and people are blurred in the saved copy and excluded from color statistics. Detection is best effort: every result carries a limitation saying detection may miss people, and "no detections" is never presented as proof that nobody is present.
- If detection cannot run, the step is marked failed, **no photo copy is saved**, and the result screen says that the colors include unmasked pixels.
- The original photo is never stored by the app. Library photos stay unchanged in Photos; camera photos are not added to Photos.
- Saved data (room names, a reduced analyzed copy, the masks, results and text) stays in the app's sandbox and is excluded from iCloud and device backups. Deleting a room or assessment removes its files after a confirmation; deleting the app removes everything.
- An exported JSON file is a separate copy controlled by the user.

Design detail: [docs/Privacy/TASK21.md](docs/Privacy/TASK21.md) and the contract's storage layout ([docs/api-contract.md §6](docs/api-contract.md#6-storage-layout-f3)).

## 11. Evaluation and evidence

| What was checked | Result | Where the evidence is |
|---|---|---|
| Automated test suite | 134 tests, 0 failures, 2 skipped (run 2026-11-30, macOS 26.7, Swift 6.3.3) | [Tests/SafeSpaceCoreTests/](Tests/SafeSpaceCoreTests/) |
| CIEDE2000 accuracy | All 34 published Sharma et al. test pairs reproduced within 0.0001, in both region orders | [reference/sharma_ciede2000.json](reference/sharma_ciede2000.json), `ColorDifferenceTests.swift` |
| Color conversions | OKLab and CIELAB values match an independent Python implementation within 0.000001 | [reference/](reference/), `ColorDifferenceTests.swift` |
| Palette method comparison | On 10 dataset images, k-means++ had lower color error on all 10; median cut was about 1.5–2× faster; both were identical across repeated same-seed runs | [docs/Palette/palette-comparison-results/](docs/Palette/palette-comparison-results/), [docs/Palette/MEDIAN_CUT_TASK.md](docs/Palette/MEDIAN_CUT_TASK.md) |
| Small-accent detection | A 5% red patch is kept as its own swatch through loading and both extractors | `PaletteAccentTests.swift`, [docs/Palette/README.md](docs/Palette/README.md) |
| Quality thresholds | Too-dark threshold revised from 0.25 to 0.08 after the original value flagged acceptable photos | `QualityCheckTests.swift`, dataset `quality_label` column |
| Privacy masking | Masked pixels are blurred and excluded; failure paths save no photo (deterministic injected detections) | `AnonymizationTests.swift`, `PrivacyMaskDerivationTests.swift` |
| Test dataset | 54 room photos (living rooms, bedrooms, kitchens, bathrooms, hallways, plus dark, bright, blurry and people-present cases) with source, creator and license for each | [Datasets/room-photos/](Datasets/room-photos/) |
| User study | See below | [Final project report](docs/SafeSpace-Final-Report.pdf), Section 14.1; prepared materials in [docs/Usability/](docs/Usability/) |

### User study (from the [final project report](docs/SafeSpace-Final-Report.pdf))

A within-subjects study with **20 non-expert adult participants** compared Safe Space with looking at a room photo without any tool. Each participant described a room's main colors and low-contrast areas once with each method; order was counterbalanced (11 manual first, 9 app first). One participant did both tasks manually, leaving 19 complete pairs. Only 2 of 20 reported caregiving experience, so participants were proxies for the target users.

| Measure | Safe Space | Manual |
|---|---|---|
| Task time, median | 150 s | 65 s |
| Task time, mean | 148 s | 76 s |
| Self-reported confidence, mean | 88% | 74% |
| Main colors listed, mean | 4.9 | 4.3 |

- Safe Space was slower for 16 of 19 participants (median +95 s, Wilcoxon p < 0.001).
- Confidence was higher with the app for 15 of 19 (median +15 points, Wilcoxon p ≈ 0.014). Comparing first tasks only, it was 83% vs. 65%.
- 17 of 19 survey respondents preferred analyzing a room with the app. "Easy to use" averaged 4.16/5, "I understood the results" 4.21/5 and "I would use this tool again" 4.05/5.
- Participants most valued the ranked palette, the contrast check and the lighting warning. The most common complaints were navigation in the comparison flow (7 of 19 negative comments), technical numbers on screen, too much text, slow analysis and imprecise box drawing.
- Answers were not scored against an answer key, so the study does not show whether the app makes answers more accurate. Two participants who used the same photo reported the identical seven-color palette.

Deviations from the planned protocol (documented in the report): a different room was used in each condition, the SUS questionnaire and background questionnaire were not given, and comprehension was not scored.

### Criteria not evaluated

The final report lists these planned checks as not evaluated or not reported: palette stability under changed lighting and white balance, quality-check agreement with the labeled image set, anonymization recall on a labeled set, on-device latency, device save/reopen round-trip results, and the 30-report wording review.

## 12. Known limitations

- **Accuracy not shown.** The user study measured confidence, time and preference, not correctness. Higher confidence without measured accuracy could mean value or over-trust.
- **Slower than looking by eye.** In the study the app roughly doubled task time (median 150 s vs. 65 s), which missed the study's own speed criterion.
- **Raw values on screen.** The result screen shows OKLCh lightness and chroma values and some technical messages (e.g. about eligible pixels), which participants found confusing.
- **Comparison flow.** Starting another two-area comparison or returning to the result was unclear to participants, and drawing boxes precisely on a phone screen is hard (there is no zoom).
- **The contrast check is not a detector.** It measures only the two areas the user draws, so it confirms or rejects pairs the user already suspects. A color difference in a photo is not proof that something is visible or accessible.
- **Photo pixels, not surfaces.** Shares describe analyzed pixels in one photo. Lighting, white balance, camera processing and viewing angle all change the measured colors; values are not measured lux or LRV.
- **Face/person detection can miss people.** Rectangles (not silhouettes) are masked, so some background is excluded too. Recall was not measured on a labeled set.
- **Small calibration sets.** Quality thresholds and the palette defaults were tuned on a small development set.
- **One photo per assessment.** A combined multi-photo palette was deferred.
- **Distribution.** The app is not on the App Store or TestFlight; free-account device builds expire after 7 days and are limited to 3 devices.
- The CLI `contrast` command is reserved and prints a usage message; two-area comparison is available in the app.

## 13. Out of scope

As recorded in the final report, SafeSpace intentionally does **not** include:

- the configurable low-stimulation profile (deferred), handrail detection or automatic region segmentation;
- a combined multi-photo palette, coordinator features (resident labels, multi-room sessions, comparison over time) or report sharing beyond JSON export;
- medical diagnosis, clinical or population-specific claims, or certifying a room as safe or suitable;
- reporting values as measured lux or light reflectance value (LRV);
- depth/LiDAR, video or augmented-reality input, floor-plan analysis or outdoor spaces;
- a server, cloud processing or user accounts;
- App Store release, testing with people with dementia, or formal privacy or regulatory certification.

## 14. Team and contributions

The team divided the work into four roles and rotated them at each build phase, so every member held every role once (final report, Appendix A.2). In Phases 5–6 (evaluation and closeout, Nov 16–29), members kept their Phase 4 roles.

| Phase (2026) | A: Color engine | B: iOS app | C: Storage and safeguards | D: Evaluation, wording, docs |
|---|---|---|---|---|
| 1: Foundation (Oct 12–18) | Layla | Kloie | Caiti | Bhavana |
| 2: Palette and result (Oct 19–Nov 1) | Kloie | Caiti | Bhavana | Layla |
| 3: Save/reopen and contrast (Nov 2–8) | Caiti | Bhavana | Layla | Kloie |
| 4: Quality and anonymization (Nov 9–15) | Bhavana | Layla | Kloie | Caiti |

Main contributions visible in the commit history:

| Member | GitHub | Main contributions |
|---|---|---|
| **Caiti McInerny** | `cai-mci` | Color-space conversions (Display P3 / Adobe RGB → sRGB) and end-to-end pipeline test; CIEDE2000 accuracy against the Python reference; cross-platform image loading with `stb_image` and Windows test fixes; expanded 40-image dataset, manifest and labels; contrast test images; first draft of the two-area comparison UI and tests. |
| **Bhavana Venkatesh** | `bhavana venkatesh` | Base SwiftUI app with camera capture; two-area comparison UI and ΔE value descriptions; result-screen layout fixes; reviewed and merged pull requests #19, #22 and #25. |
| **Kloie Kim** | `KloieK`, `Kloie Kim` | Core package structure; CIEDE2000 with Sharma tests and Python reference; data/API contract; palette tests and loader fixes; findings wording templates; `safespace-cli analyze` and S1 baseline script; on-disk assessment storage (save, reopen, delete); photo quality metrics; anonymization review fixes; storage statement and delete confirmations; accessibility and legacy-assessment fixes. |
| **Layla Donia** | `layladonia`, `layladonia1` | README and project setup; `assessment.json` v0 and step states; first 20 licensed test images; palette analysis in the app; median-cut baseline and method comparison; face/person anonymization with Apple Vision; usability study materials; final UI design, app icon, launch screen, color names and limitation cleanup; repository releases. |

One member developed on a Windows laptop without Xcode, so the color math, wording, storage models and command-line tool were kept free of Apple-only imports, and work that needed Xcode or an iPhone was paired with a Mac-based teammate (final report, Appendix A.2). Commit counts per person are in [docs/RELEASE_NOTES.md](docs/RELEASE_NOTES.md#contribution-snapshot). Full history: [GitHub Insights → Contributors](https://github.com/layladonia/SafeSpace/graphs/contributors).

## 15. Release history

| Tag | Date | Summary |
|---|---|---|
| `v0` | 2026-10-05 | Initial repository and README |
| `v0.1` | 2026-10-20 | SwiftUI shell, color conversions, CIEDE2000, first test images |
| `v1.0` | 2026-11-11 (release published) | Palette engine, storage, CLI, photo quality metrics |
| `capstone-final` | 2026-11-30 | Final archival release: privacy masking, two-area comparison, final UI ([release notes](docs/RELEASE_NOTES.md)) |

## 16. Licenses and attribution

- Room photos in `Datasets/room-photos/` come from Wikimedia Commons and other openly licensed sources. Each image's creator, license and source page are listed in [`manifest.csv`](Datasets/room-photos/manifest.csv); follow each image's license, including attribution and share-alike terms.
- `Sources/CStbImage/include/stb_image.h` and `stb_image_write.h` are by Sean Barrett and are public domain (or MIT, at your option).
- CIEDE2000 test data is from Sharma, Wu and Dalal, "The CIEDE2000 Color-Difference Formula: Implementation Notes, Supplementary Test Data, and Mathematical Observations" (2005).
- Apple, iPhone, Xcode, SwiftUI and Vision are trademarks of Apple Inc. SafeSpace is not affiliated with Apple.

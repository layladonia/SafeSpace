# SafeSpace

An iPhone app that analyzes a room photo on the device and gives a plain-language description of its color environment, for people who maintain rooms for others with sensory sensitivities.

Texas A&M University, CSCE 482 Senior Capstone, Fall 2026 (Hammond section).

**Team:** Layla Donia · Kloie Kim · Bhavana Venkatesh · Caiti McInerny
**Instructor:** Dr. Tracy Hammond · **TA:** Fatemeh Mirhoasseini · **Sponsor:** Dr. Nadim Adi

**📖 Full documentation: [DOCUMENTATION.md](DOCUMENTATION.md)** · Final report: [docs/SafeSpace-Final-Report.pdf](docs/SafeSpace-Final-Report.pdf)

> **Not a safety rating.** SafeSpace measures and describes colors in a photo. It does not certify that a room is safe, accessible or suitable for any person or condition.

## What it does

- Take or choose a room photo; all analysis runs on the iPhone, with no server or account.
- See up to eight named color swatches with the share of the photo each covers, plus plain-language findings and their limitations.
- Draw boxes on two areas to get their CIEDE2000 color difference.
- Get warnings for dark, overexposed, blurry or low-resolution photos; faces and people are blurred and left out of the color results.
- Save, reopen, delete and export assessments, stored only on the iPhone.

## Quick start

Requires a Mac with Xcode and an iPhone or the iOS Simulator (iOS 17.6+).

```bash
git clone https://github.com/layladonia/SafeSpace.git
```

```bash
cp App/Config/Local.xcconfig.example App/Config/Local.xcconfig
```

Fill in your Team ID in `Local.xcconfig`, open `App/SafeSpace/SafeSpace.xcodeproj` and press Run. To build and test the core library:

```bash
swift test
```

See [DOCUMENTATION.md](DOCUMENTATION.md) for architecture, methods, privacy, evaluation results, limitations, scope and team contributions.

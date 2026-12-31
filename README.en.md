# Micro-Texture QR Anti-Counterfeit · 微印盾

A QR code can be copied. The texture underneath it cannot.

Every label carries a micro-texture created by the printing process itself. Scan it, photograph it, and the platform compares that photo against the one record saved for that single label — original print, or a copy?

**No new label stock. No new substrate. No change to your print process.** The label you print today is the label you keep printing.

> This repository documents the method and shows real screenshots from a running system. **No source code and no algorithm implementation here.** How to work with us is at the end.

[中文版](README.md)

---

## Why this label is genuine

Two things are checked, not one.

**The code value** — issued by us in batches. A counterfeiter cannot get a clean batch of unused codes.

**The texture** — the random print residue captured when the label was enrolled. Codes can be photographed, photocopied and reprinted. That texture cannot be reproduced per label.

- Code value answers: *was this code issued by us?*
- Texture answers: *is this physical label the one we enrolled?*

Both must pass.

---

## What the texture actually is

Not a pattern we print. The residue the printing process leaves behind, at four scales:

| Layer | Physical source | Typical size |
|---|---|---|
| Substrate | Paper fibre, uneven coating, ink absorption | 5–50 μm |
| Ink dot | Droplet spread, satellite dots, halftone distortion | 10–100 μm |
| Registration | Sub-0.1 mm misalignment between colour passes | 20–100 μm |
| Edge | Grey transition band along every module boundary | 10–30 μm |

Stacked on a 10 mm label, these four layers produce a pattern that is **unique per label and cannot be pre-computed**. It is not designed, it grows. Same press, same paper, same file, printed again — the randomness is re-rolled and never repeats.

**Why copying fails:**

| Copy method | What physically happens | Result |
|---|---|---|
| Photocopy | Scanner optics smooth out 30 μm structures; the reprint re-randomises | Outline kept, detail gone |
| Photograph and reprint | Lens distortion + JPEG blocking + a new print randomisation | Double contamination |
| Screen photo | Pixel grid adds moiré | Periodic fake structure |
| Reprint from the original file | Plate / printhead re-images | A new label, unrelated to the stored record |

A copier has an optical limit; 30 μm structures do not survive it.

---

## How capture works

Enrolment and verification use two different imaging setups. They are not interchangeable.

**Enrolment uses a capture station.** Industrial camera, fixed lighting, fixed distance and angle. A 10 mm QR label, version 4, is 33×33 modules — about 0.3 mm per module. To resolve the grey transition band on a module edge, one module must cover 20–30 pixels, which means the label fills at least 800×800 px in frame. The station is built to that spec; nothing is adjusted by hand on site.

**Verification uses a phone.** Customers, store staff and inspectors scan with a phone, so lighting and angle are uncontrolled. Four quality gates run before any comparison: sharpness (gradient energy), angle (homography deviation), glare (highlight pixel ratio), exposure (histogram clipping). Fail any gate, the user is asked to retake — no comparison is attempted.

This matters. Comparing a blurry photo produces a "no match" verdict, and a blurry photo is not a counterfeit.

---

## How matching works

Four steps, not a pixel diff.

**1. Geometric normalisation.** Three finder patterns give a homography; the photo is rectified to a front view. Module coordinates come from the decoded code, so an ideal template can be generated for that exact label.

**2. Registration.** Sub-pixel alignment against the template, to 0.1 px. Misalignment turns everything else into noise.

**3. Three feature families.**

- **Residual texture field** — measured image minus ideal template; keep the high-frequency part that is stable across captures.
- **Module edge profiles** — grey profile along the boundary normal; rise width, overshoot, noise spectrum. Insensitive to global exposure.
- **Finder pattern contours** — 12 edges, each with random deviation, converted to a normalised sequence.

Each family produces a score, weighted by print process. Weights and thresholds are calibrated per product category — flexo and inkjet have completely different texture statistics, and one parameter set would be wrong for both.

**4. Score and verdict.** A combined score above threshold passes. Scores are kept at full precision, so when something goes wrong you can pull the score, the photo and the threshold and say whether it missed by 0.002 or 0.3.

Deeper technical write-up: **[docs/recognition.md](docs/recognition.md)**

---

## What the system does and does not claim

**It answers one question: is this label the one enrolled at production?**

- Label genuine → the product is very likely genuine, but re-labelling, opening and channel diversion are still possible.
- Label fake → this label is a copy; the product itself cannot be judged from it.

Also: **there is no "verify-once-then-void" mechanism in this version.** A genuine code can be verified unlimited times, and passes every time. Preventing one genuine code from being copied onto a thousand products is channel control, not this system.

---

## System components

| Component | Role | Operated by |
|---|---|---|
| Label | Carries code value and texture, one per item | Printer / production line |
| Capture station | Industrial camera + fixed light, enrolment | Printer / production line |
| Mobile scan page | Scan, shoot, verdict in seconds | Customer, staff, inspector |
| Cloud platform | Category and press parameter profiles, accounts | Brand administrator |
| Verification console | Records, statistics, image quality check | Operations and QC |

---

## Nothing about your current labels changes

**No dependency on substrate or process.**

The texture is not something we add — it is what printing leaves behind. Paper, adhesive stock, coated board, PET, PVC, lamination, foil; flexo, offset, digital, inkjet, thermal transfer: if the code is printed, the texture is there and can be captured. Four processes are already running in production — flexo, digital, offset and inkjet — with parameters calibrated per category, so customers do not tune anything.

**Your existing labels stay as they are.**

Same stock, same ink, same press, no chip, same layout, same packaging. Still your 10 mm, version 4 code. The only added step: labels pass through the capture station once for enrolment. Not a phone photo — an industrial camera with fixed lighting, no manual adjustment on site. Labels already printed and in the field can be enrolled by putting a sample sheet on the station.

---

## Real numbers from a running system

Not a demo dataset:

- 5 product categories in use, covering flexo, digital, offset and inkjet
- 680 codes, 5 operator accounts
- **3,546 verification records** — 1,538 passed, 2,008 flagged suspicious
- Each record holds time, category, operator ID, device ID, location, match score and verdict

Screens below are from the running system. UI labels were translated to English for this page; the production console itself runs in Chinese.

![Verification console](screenshots/en-verify-records.jpg)

Evaluation against photocopied and reprinted samples:

![Evaluation report 1](screenshots/en-evaluation-1.jpg)

![Evaluation report 2](screenshots/en-evaluation-2.jpg)

---

## Where the error comes from

1. **Device-to-device colour shift** — different phone cameras sharpen, denoise and white-balance differently, so the same label scores slightly differently. Fixed client and capture guidance reduce it; it cannot be eliminated.
2. **Specular glare** — laminated, coated or metallic stock hides texture under highlights. The only honest answer is "retake".
3. **Age and wear** — a label that has been rubbed for two years has physically changed; scores drop. Handled by record history and re-enrolment.

Two more are deliberate scope limits: labels under 8 mm carry too little information, and low-resolution print (ordinary thermal) is too weak — we sample and assess before taking the job.

---

## Compared with ordinary QR anti-counterfeit

| Approach | What it relies on | Cost to copy |
|---|---|---|
| Plain QR redirect | A page asking for a code | Photograph it |
| One-code-one-item + first-scan alert | Time window | Wait, or copy |
| Encrypted QR / hidden code | Secret algorithm | Get the algorithm |
| **Per-label micro-texture matching** | **Physical print randomness** | **Reproduce a micron structure — not feasible** |

---

## Demo account (read-only, on request)

No credentials in a public repository. Message me and I will issue a read-only account.

- Two entry points: enrolment console and verification console
- Role: company staff, read-only business data; cannot change accounts or records
- 90-day validity, expires automatically
- Real production data, not a purpose-built demo page

---

## What is in this repository

```
README.en.md           This document (English)
README.md              Chinese version
docs/recognition.md    Recognition detail: texture scales, capture, four-step matching, error
docs/how-it-works.md   Three feature routes, trade-offs, open problems
docs/workflow.md       Enrolment, verification, audit trail
screenshots/           Console and evaluation reports (Chinese originals + English versions)
assets/fiverr/         Fiverr gig cover images
```

**Not here:** algorithm implementation, feature extraction code, model parameters, customer data, source code.

---

## Licence and contact

Documentation: CC BY-NC-ND 4.0 (share with attribution, no commercial modification).
「微印盾」and the algorithm are owned by Shanghai Mazhi Software Co., Ltd. (上海码知软件有限公司).

- Zhou Benhua, Shanghai, China (UTC+8)
- WeChat / phone: +86 136 7195 4865
- Email: zhoubenhua@163.com

**Three kinds of partner we are looking for:**

1. **Printers and label converters** — you already print labels; add an originality check and charge per label.
2. **Brands** — hangtags, packaging stickers, tamper seals where photocopying is the threat. Start with one small batch.
3. **Peers** — print-texture feature extraction, recapture detection, cross-device imaging consistency. Happy to compare notes.

# jlklink

All links for JLK, on one mobile page. Visitors at the International Stroke Conference (ISC) 2027 open it by scanning a QR code at the JLK booth.

**Live page:** https://jimmynam0103.github.io/jlklink/

**Event:** International Stroke Conference 2027, Houston, Booth #407

## What Is on the Page

| Section | What it does |
| --- | --- |
| Upcoming Event bar | Opens the [official ISC 2027 floor plan](https://isc2027.mapyourshow.com/8_0/exhview/index.cfm?selectedBooth=407) in a new tab, with the JLK booth pinned |
| Tap Me! | Short interactive illustration: scan, turn the image file into data and upload it to AISCAN, de-identify, build a 3D brain, turn it by finger to find the lesion (or tap Use JLK), sort the scans by sequence into a Patient Timeline (sample times, no real patient) behind AI Reports Designed For Your Research!. Then data from many places comes together as a globe, with the unicorn of the JLK logo above the place where the data arrives, Fully Scalable! and a link to the [CRCS-K paper](https://doi.org/10.1161/JAHA.126.050940). Scan Again! starts over with another finding. The places on the globe are illustrative, not JLK sites. Land shapes: Natural Earth, public domain |
| AISCAN | [AISCAN paper](https://doi.org/10.1161/JAHA.126.050940) and demo request. Research purpose only |
| STROGENT, FASTRO | Short description and a link to each product page |
| Request a Live Demo, Contact JLK | [JLK contact page](https://www.jlkgroup.com/en/contact/) |
| Clinical Publications | Two recent papers and the [full list](https://www.jlkgroup.com/en/publications/) |
| Schedule a Meeting | Calendly booking inside the page, in Houston time |
| Visit our Website | [jlkgroup.com](https://www.jlkgroup.com/en/) |
| Footer | LinkedIn, YouTube, email, US phone number, and office addresses |

The brain images in the illustration are computer drawings with illustrative arteries and made-up lesions, which take turns: large vessel occlusion (MCA), ischemic stroke (MCA, ACA, PCA, PICA) and hemorrhage (intracerebral, intraventricular, subarachnoid, subdural, epidural). They are not diagnostic output.

The algorithm shown with each finding is set in `ALGO` in `index.html`: JLK-LVO for large vessel occlusion, JLK-PWI for other ischemic strokes, JLK-SDH for subdural hemorrhage and JLK-ICH for all other hemorrhages.

The 3D brain surface comes from the openly licensed sample brain of the pycortex project, not from a JLK patient. Its license is in `THIRD_PARTY_LICENSES.txt`; keep that file.

The page font is Outfit (SIL Open Font License 1.1). The headline and the scan animation use a version of it with cut letters, made to match the AISCAN logo. It has capitals, digits, and basic punctuation only, so text there always appears in capitals. The font license is in `THIRD_PARTY_LICENSES.txt` too.

The layout of the brain and arteries is aligned to the MNI ICBM152 average brain atlas. Copyright (C) 1993-2004 Louis Collins, McConnell Brain Imaging Centre, Montreal Neurological Institute, McGill University. The full notice is in `index.html`; keep it there.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: text, styles, scripts, logos, and fonts in one file |
| `THIRD_PARTY_LICENSES.txt` | Licenses of the brain surface and the font. Do not delete |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `README.md` | This file |

There is nothing to install or build in this repository. The Calendly calendar is the only part of the page loaded from another service.

## How to Update

1. Open `index.html` on GitHub and select the pencil icon.
2. Use Ctrl+F to find the text or link, then change it.
3. Select **Commit changes** on the `main` branch.
4. Wait about a minute, then refresh the live page.

The QR code only stores the page address, so it keeps working after any edit. Renaming the repository or the GitHub account changes the address and breaks printed QR codes.

## Before the Event

- Scan the printed QR code with an iPhone and an Android phone.
- Tap the event bar and check that the floor plan still shows Booth #407.
- Check that the Calendly times match the booth schedule.
- Open every other link once.

## Contact

JLK US, Inc.: [us@jlkgroup.com](mailto:us@jlkgroup.com), +1 530-601-3259

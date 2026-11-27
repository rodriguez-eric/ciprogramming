# CI Programming Lab — SLHS 553

An interactive, self-contained cochlear implant programming teaching website based on the uploaded **Lecture 04: Evaluating CI post-operative performance and CI programming**. Includes manufacturer comparisons, MAP editing, T/upper level measurement, IDR/compression, activation and impedance, eSRT repeated waveforms, ECAP, coding strategies, frequency allocation, aided audiometry, pulse/compliance, bimodal/bilateral considerations, longitudinal patient cases, and clinical-note export.

## Run locally

Open `index.html` in a modern browser. No build process, external packages, API keys, or network connection are required.

For a local development server, run `python3 -m http.server 8000` in this folder and open http://localhost:8000.

## Publish on GitHub Pages

1. Create a public GitHub repository (for example `ci-programming-lab`).
2. Upload `index.html`, `styles.css`, `script.js`, and this README **to the repository root**.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**; select `main` and `/ (root)`; save.
4. Wait for deployment, then open `https://YOUR-USERNAME.github.io/ci-programming-lab/`.

No configuration or path changes are necessary for a project-site URL.

## Scope and clinical caveats

**Educational simulation only.** The app does not interface with implants or programming software. Numerical electrical levels, impedance flags, eSRT and ECAP thresholds, patient responses, waveform morphologies, frequency allocations, and pulse compliance are invented teaching examples. The website does not predict patient outcomes or establish clinical fitting levels. Manufacturer-specific units (CU, CL, qu) are **not interchangeable**; values shown in shared interactive controls are normalized illustrative levels, not manufacturer-calibrated settings. Avoid entering patient identifiers.

The source lecture provides the following topics and teaching examples:

- Slides 13–18: manufacturer processors and coding strategies.
- Slides 19–20: activation and follow-up mapping sequence.
- Slide 23: impedance and Ohm's law.
- Slides 28, 37–48: lower levels, detection methods, and aided thresholds.
- Slides 49–54: upper levels, loudness scaling, eSRT and pediatric considerations.
- Slides 55–61: IDR and sensitivity examples.
- Slides 62–66: mapping functions, Q, maplaw, channel gain, volume.

**Verify before teaching as current manufacturer fact:** current processors and software versions, electrode count and numbering for specific arrays, current programming unit definitions and allowed ranges, lower/upper level measurement protocols, input dynamic range and sensitivity controls, coding strategy availability, actual compression and AGC behavior, impedance and compliance cutoffs, ECAP/eSRT acquisition protocols, and electrode-frequency allocation tables. Manufacturer software UI is not reproduced.

## Activities and data

Each module includes an interactive exercise and/or knowledge check. Progress is stored locally in the browser. The report module exports a `.txt` teaching note or a `.json` session snapshot. Nothing is sent to a server. Browser refresh resets most active trial data; only visited-module progress persists.

## Suggested next iterations

- Add instructor-authored answer keys and scored assignments.
- Replace illustrative waveform functions with validated, literature-supported educational models.
- Add manufacturer-verified parameter tables with version dates.
- Add accessible keyboard navigation and additional screen-reader descriptions for plots.
- Add speech stimuli only when usage rights and appropriate calibration are established.

## License

Teaching demo source provided for local adaptation. Third-party manufacturer names are used descriptively. No manufacturer endorsement is implied.

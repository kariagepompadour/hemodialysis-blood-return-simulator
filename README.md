# Hemodialysis Blood Return & Termination Simulator

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser%20(PC%20%2F%20Tablet)-green)
![Language](https://img.shields.io/badge/Language-English%20%2F%20Japanese-orange)

<table>
<tr>
<td valign="top" width="480">

日本語版: [README.ja.md](README.ja.md)

An interactive, browser-based educational simulator for practicing **hemodialysis blood return (saline displacement rinseback & auto rinseback), clamp/pump interlocks, decannulation, thrill-checked hemostasis, sealed sharps/circuit waste disposal, bedside and console cleaning, and glove removal with hand hygiene**.

Designed around **manual saline-displacement rinseback** to build foundational understanding for routine safety and emergency/disaster contingencies, while also allowing trainees to switch to **Auto Rinseback** and **Saline Bag / Online (dialysate)** fluid sources. Includes a **"💡 Lecture" button** that circles and blinks the next recommended control whenever a beginner gets stuck.

**Live demo:** https://kariagepompadour.github.io/hemodialysis-blood-return-simulator/

**Recommended:** a PC or tablet (it opens on a phone, but the screen is small and hard to operate)

**Bug reports & feedback:** use the "📮 Feedback" button in the app, or [this form](https://docs.google.com/forms/d/e/1FAIpQLSeFubPbCMs8x3hFxMKXE5KsN56Ke3uGzG4L-SAMbI5nE-nPog/viewform) (we cannot promise individual replies)

</td>
<td valign="top" width="320">

<img src="poster_en.png" width="320" alt="Hemodialysis Blood Return & Termination Simulator poster (EN)">

</td>
</tr>
</table>

> **⚠️ Medical Disclaimer**  
> This software is an educational training simulator only and is not intended for clinical diagnosis, patient treatment, or as a substitute for official medical device instructions. Content is aligned with the Japanese Association of Dialysis Physicians' *Guidelines for Standard Hemodialysis Procedure and Prevention of Infection in Maintenance Hemodialysis Facilities (6th ed.)* and the Japanese Society for Dialysis Therapy's *Specialist Training Manual (6th ed.)*, but exact procedures vary by facility and manufacturer. Always follow your institution's manuals and manufacturer IFUs in clinical practice.

---

## Key Features

1. **Manual Saline-Displacement Rinseback Focus + Auto Rinseback Mode**
   - **Manual Rinseback (Default):** Using the substitution line (a saline bag, or dialysate in online mode), step through arterial-side displacement and dialyzer/venous-side displacement with pump ON/OFF (`Spacebar`) and clamp states. Before rinseback, press "■ End HD" on the console to stop dialysate flow and ultrafiltration, which also stops the anticoagulant (heparin) syringe pump (it can be stopped earlier by tapping it, e.g. when the order says to stop heparin before the end). Then, with the pump still running at a low flow, open the fluid line so the air and blood at the Y-port move toward the pump (so clots are not pushed into the patient; as in the dialyzer package insert). Stop the pump to return the A-side by gravity, then shut the A-side and run the pump for the V-side.
   - **Auto Rinseback Mode:** Experience automated rinseback sequences while verifying required clamp states and fluid supply. Starting auto rinseback also ends dialysis (dialysate flow and UF); the console holds the pump stopped while the A-side returns by gravity, then runs the pump to return the V-side once the Arterial clamp is shut.
2. **"💡 Lecture" Button (Next-Step Spotlight)**
   - Whenever a trainee is unsure what to click next, toggling **"💡 Lecture"** highlights the exact next clamp, pump control, or termination button with a blinking ring and explains why. During observation steps (just watching and waiting), it circles the progress display instead of something to press.
   - A start screen summarizes the flow and controls when the app opens ("Do not show this again" to skip). After the last step (hand hygiene) the completion screen opens directly, with "Start over" or continuing to the circuit setup & priming app. "◀ Setup app" in the header also switches at any time (it asks first if you are mid-practice).
3. **Guideline-Aligned Termination, Hemostasis & Infection Control**
   - **Hand Hygiene & PPE:** Emphasizes hand hygiene before and after procedures, wearing fresh disposable gloves (plus gown/apron, mask, eye protection as indicated), and immediate glove disposal followed by hand hygiene.
   - **Decannulation & Hemostasis:** Covers pump stop, clamp closure, a blood pressure check before needle removal ("🩺 Measure BP" on the console), removing each needle by tapping it on the arm (or both at once with card ①), and thrill-preserving compression (~5 min) followed by gradual release (5–10 min) and a hemostasis check at ~15 min -- plus, on the completion screen, gauze sizing (folded in thirds, then thirds again) and three-finger pressure, what to check if bleeding continues past 15 minutes, and the main causes of re-bleeding.
   - **Sealed Disposal & No Recapping:** Disposes used needles directly into a puncture-resistant container without recapping, seals used dialyzer/tubing as a closed circuit for infectious waste, cleans and disinfects the bed rails, over-bed table, chair and console exterior after every session with 0.05–0.1% sodium hypochlorite or similar (JADP GL Ch. 3-III, Level 1A; floors and walls need no disinfectant), and performs hand hygiene right after removing gloves.
   - **Step Order:** ① Decannulate → ② Sharps right away → ③ Hemostasis → ④ Seal & dispose circuit → ⑤ Clean bedside & console → ⑥ Gloves & hand hygiene. When needles are removed one at a time, each one can go into the sharps container right away with ②. Skipping ahead shows which step to do first.
4. **Bilingual Interface (`EN / JP`) & Responsive Layout**
   - Designed for PCs and tablets (it still opens without breaking on a phone in portrait), with instant language switching.

---

## 💡 Tips: How Rinseback Is Done & Cleaning Markers

The same tips appear on the rinseback-complete and cleaning screens.

- As a teaching tool, this app's manual rinseback follows the dialyzer package insert (Nikkiso FDZ): flush the Y-port toward the pump → A-side by gravity → V-side by the pump.
- Real practice varies a lot with the circuit and console. Some units leave it to the console's auto rinseback (e.g. D-FAS); others disconnect the A-side and return through a branch of the priming line. The reasons given for each step also vary, so follow your product's insert and your unit's manual.
- Some units mark cleaning at a glance, e.g. leaving the pump covers open until cleaned, or using the syringe-pump plunger position.

## 💡 Tip: Hemostasis for a Graft (AVG) or a Superficialized Artery

This app practises on a native AV fistula (AVF). A graft (AVG) runs at higher internal pressure through a single channel, so pressing too hard risks clotting it off -- press with two fingers, just enough to still feel the thrill. A superficialized artery runs at an even higher pressure than a fistula, so it needs firmer compression: press a bit firmer for the first 5 minutes, then a bit lighter for the next 10 (if using a hemostasis belt, wrap it a bit tighter than for a fistula, and check the radial pulse and finger color so it isn't too tight).

## 💡 Tip: How Many People Rinseback Takes

The guideline says it is safest to have one person remove the needles and another operate the console's rinseback controls. It also allows one person to do both, provided the needles come out only after the saline-displacement rinseback and every console-panel step are finished -- which is the order this app follows (finish rinseback, then decannulate).

## Related Educational Tools
- **Companion Setup & Priming Simulator:** [hemodialysis-setup-simulator](https://github.com/kariagepompadour/hemodialysis-setup-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-setup-simulator/))
- **[Virtual Anesthesia Machine — B. Braun Diapact CRRT Simulation (University of Florida)](https://vam.anest.ufl.edu/simulations/dialysissimulation.php)**
- **[OPENPediatrics Peritoneal Dialysis Simulator](https://www.openpediatrics.org/assets/simulator/peritoneal-dialysis-simulator)**

---

## License & Author
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Author:** KARIAGEPOMPADOUR
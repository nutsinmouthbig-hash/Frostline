# Frostline — Winter Treatment Companion

A static HTML/CSS/JavaScript prototype for the CodeTheCure Winter Hackathon.

## Run locally

1. Open this folder in VS Code.
2. Open `index.html` in a browser, or use VS Code's Live Server extension if you already have it installed.
3. For a simple local server, open a terminal in this folder and run:

   ```bash
   python3 -m http.server 8000
   ```

4. Visit `http://localhost:8000` in Brave.

## Features

- Exposure journal with date, context, experience, intensity, duration and notes.
- Local browser storage (data stays in the current browser profile on this device).
- Descriptive pattern summaries based on the user's own entries.
- Customisable preparation checklist.
- Printable care-team report.
- Research/source links and safety limitations.
- Optional fictional demo entries.

## Important limitations

This is an educational prototype, not a medical device. It does not diagnose, predict, triage, or recommend treatment. It uses fictional data only when the user explicitly loads demo data. Do not enter real patient-identifying information into a public demo. Medical content should be reviewed by an oncology professional before any real-world deployment.

## Evidence used for the problem framing

- Dorset County Hospital NHS Foundation Trust, Oxaliplatin Patient Advice Leaflet: https://dchft.nhs.uk/leaflets/oxaliplatin-patient-advice-leaflet/
- US Department of Veterans Affairs, Oxaliplatin, Nutrition and Cold Sensitivity: https://www.nutrition.va.gov/NUTRITION/docs/UpdatedPatientEd/OxaliplatinNutritionandColdSensitivityOct2023.pdf
- Cancer Research UK, Oxaliplatin: https://www.cancerresearchuk.org/about-cancer/treatment/drugs/oxaliplatin-eloxatin
- Cancer Research UK, FOLFOX: https://www.cancerresearchuk.org/about-cancer/treatment/drugs/folfox

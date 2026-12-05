# সখী (Shokhi): women's health passport and referral network — MVP demo

**মেয়েদের ও নারীদের জীবনচক্রভিত্তিক স্বাস্থ্যসেবা**
One girl. One health journey. Lifelong care.

Live demo: `https://<your-username>.github.io/shokhi-demo/` (replace with your link once GitHub Pages is on)

## What this is

A clickable prototype for the Bangladesh e-Health Hackathon 2027, by Prophecy Digital Health, partner project of REMS Connect. It shows how a community health worker finds a girl or woman, reviews her with approved non-diagnostic questions, raises a green, amber or red flag with its reason, refers her to a verified service, and follows the referral until a care plan comes back.

- Eight demo cases across all five life stages, from age 6 to 56
- Bangla and English, with Bangla numerals in Bangla mode
- Her Passport, receiving clinician, REMS Connect and manager dashboard views
- National data exchange panel: what goes to the Shareable Health Record, DHIS2 (DGHS), DHIS2/eMIS (DGFP) and REMS Connect at each step, as HL7 FHIR R4 resources, and what is withheld
- সখী life-course kits linked to each pathway

## Run it

No build step and no server. Open `index.html` in a browser, or publish the folder with GitHub Pages (Settings › Pages › Deploy from a branch › `main` › `/ (root)`). Fonts load from Google Fonts; everything else is in this folder.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole demo: layout, Bangla and English text, case data and logic |
| `assets/` | Case photos and সখী kit images |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Important

All patients, workers, identifiers and figures are fictional sample data. The national data exchange is simulated: it is designed for the national Shareable Health Record (Bangladesh Core FHIR IG, FHIR R4) and DHIS2, and is not connected to any live system. Protocol thresholds are for demonstration and need national clinical sign-off. Facilitators do not diagnose or prescribe.

© Prophecy Digital Health, a business brand of Prophecy Australia Pty Ltd.

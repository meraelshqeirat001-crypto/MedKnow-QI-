# MedKnow-QI

Bilingual (English/Arabic) academic prototype for clinical knowledge management and healthcare quality improvement.

## GitHub Pages deployment
1. Create a GitHub repository named `MedKnow-QI` (or your preferred name).
2. Upload **all files and folders inside this package** to the repository root. Keep `index.html`, `manifest.json`, `sw.js`, and `icons/` at the root level.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Open the published Pages URL. On supported browsers, use the browser's install option to add the PWA.

## Local data and privacy
- This version uses browser `localStorage`; no Firebase, login, cloud sync, or server database is configured.
- Data stays in the same browser profile on the same device. It is not automatically synchronized across devices.
- Use **Reports & Data → Export full JSON backup** before clearing browser data or changing devices.
- Never enter patient identifiers, medical record numbers, names, or identifiable health information.
- All preloaded KPI figures, scenarios, thresholds, and sample improvement results are illustrative/simulated. Verify all clinical policies and standards with current institutional sources.

## Dependencies
The original Gemini prototype uses Tailwind CSS, Lucide icons, and Chart.js from public CDNs. The application shell and local data features work as a static GitHub Pages site; internet access is required for CDN-hosted styling/icons/charts.

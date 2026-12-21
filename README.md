# JDA Gas Insight • CHN — prototype v0.1

## Deployment
- Intended GitHub owner: `effchn0`; repository: `chn-jda`; GitHub Pages: `https://effchn0.github.io/chn-jda/`.
- Create the repository under effchn0 if absent, put `index.html` at the root of the `main` branch, enable GitHub Pages from main / root. `index.html` is self-contained; no build step needed. Review information classification before making a repository/site public. Do not publish actual plant readings or internal data without authorization.
- Local preview: open `index.html` with a browser; no external dependencies until Google sign-in. For OAuth use the served HTTPS GitHub Pages URL or an authorized localhost origin.

## Google Sheets (private)
1. In **eff.chn0@gmail.com**, create/import workbook `CHN_JDA_Settings.xlsx` into a native Google Sheet. The two tabs are named **Settings** and **Readings**. Alternatively import `Settings.csv` and `Readings.csv` into the respective tabs. Keep the key column unchanged. Values are in column B; blank values are unknown. Do not grant public access just to make sync work.
2. Configure a Google Cloud OAuth Web Application client under the intended organization/account, enable the Google Sheets API, authorize JavaScript origin `https://effchn0.github.io` (not a path), configure consent and user access. No client secret belongs in the site. Follow organization approval requirements.
3. Open Settings in the web app, enter the native Spreadsheet ID and Web OAuth Client ID, Connect and choose `eff.chn0@gmail.com`. The app checks the authenticated email. It reads Settings and Readings (polling default 60 s) and writes Settings column B only after explicit confirmation. Access tokens remain in memory. Disconnect when done.
4. For a reported reading, append a row to `Readings`: timestamp as ISO 8601 with `+07:00` (plain text), point code (`JDA`, `RG1`, `MR`, `RS`, `TP1`, `TP2`, `RG_C1`, `RG_C2`), numeric pressure, `barg` or `psig`, source, note. The web displays the latest reported reading per point; click "ใช้ค่าที่วัดล่าสุด" to use the selected point as simulation input. Do not confuse sheet polling with SCADA telemetry.
5. If not connected, simulation uses embedded Rev.03 settings and optional browser-local overrides. Import/export CSV is supported; local overrides are not saved to Google unless explicitly pushed. Use the private workbook as source of truth once connected.

## Engineering scope
- CHN-C1: Gorter Cg equation; actual SSV and downstream losses unknown. CHN-C2: RMG KG subcritical equation with density correction; 2 SSV approximation. No stable regulator output predicted if capacity cannot maintain setpoint; no GT flange estimate where loss is unknown.
- A selected pressure propagates through a static fixed-loss network; upstream inferred pressure is an estimate, not actual. RG1 ΔP fixed at 50 psi and normal cap 950 psig are assumptions. Pipeline and C1 unknown losses default 0 (excluded), not verified zero.
- Linepack: lumped inventory, fixed T/Z and ΔP; excludes transient/friction unless explicitly entered as fixed losses, other gas users, isolation and actual trip behavior. 900 psig contract minimum is at MR; 800 psig is a study floor at RS, not operating approval. OEM TP limits are separately reported.
- Source: CHANA_RS_Minimum_Gas_Pressure_Rev03.pptx, 24 slides, 21 Dec 2026. Engineering Study tab preserves the slide text/tables as reference; live diagram and curve are in Dashboard. No original slide screenshots or SCADA data embedded.
- Regression tests (browser-local): C1 Full BL RG 38.30 barg; C2 Full BL RG 54.12 barg / SSV 54.80 barg; 120 MMSCFD C2 RG 49.10 barg / SSV 49.59 barg; RS at 50 barg leaves 0.41 bar theoretical capacity margin; linepack depletion 26.92 psi / 2h (120 MMSCFD). Minor rounding versus Rev.03. Not a validated operational model.

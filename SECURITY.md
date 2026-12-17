# Privacy Policy — DIABOLIC EUROPE v3.0

**Last updated:** 2026

**Owner:** Condor2026 / SpectrumSecurity
**Project:** DIABOLIC EUROPE v3.0
**License:** GPL-3.0-or-later

---

## 1. Summary

**DIABOLIC EUROPE** is a local, self-hosted OSINT tool. It does not operate any central server, does not require accounts, does not collect telemetry and does not send any user data to third parties. Everything the tool processes stays on the machine where you run it.

---

## 2. Who we are

The tool is developed and maintained by **Condor2026 / SpectrumSecurity** and released as open source under the GPL-3.0-or-later license. The maintainers do not run a hosted instance of the tool and have no access to your data.

---

## 3. What data the tool processes

### 3.1. Public information collected from third-party sources

The tool fetches **publicly available** pages and RSS feeds from third-party media outlets, official CERTs, cyber publications and government portals (the full list is defined in `DEU.py` under `FUENTES_BASE`).

For each article it extracts:
- title
- short description / snippet
- publication date
- original URL
- source name
- inferred category (physical crime, street conflict, cybercrime, war/hybrid)
- inferred severity and confidence score
- approximate geolocation (city or country level)

This data comes from public web pages. No authentication is bypassed, no paywall is circumvented and `robots.txt` is honoured when enabled with `--robots`.

### 3.2. Data stored locally on your machine

The tool writes its own data files in the working directory:

| File | Content |
|---|---|
| `diabolic_europe.json` | Collected events, alert history, alarm history, configuration |
| `diabolic_europe_backup.json` | Automatic backup of the main database |
| `url_cache_eu.json` | Cache of source URLs used for auto-discovery |
| `estado_fuentes_eu.json` | Per-source status (last scan, errors) |
| `diabolic_europe.log` | Application log |
| `graficos_estaticos/` | Pre-generated PNG charts |

**None of these files are transmitted to the maintainers or to any third party.**

### 3.3. Data the tool does NOT collect

The tool does **not** collect, store or transmit:
- personal names, email addresses or phone numbers of users
- user accounts, passwords or authentication data
- browser fingerprints, cookies or tracking identifiers
- IP addresses of the tool's users
- telemetry, analytics or crash reports
- location data from the device running the tool

---

## 4. Web panel

The web panel runs on `http://localhost:5016` by default. It is bound to the local machine and has **no authentication**. Do not expose it to the public internet without adding your own reverse proxy and access controls.

The web panel:
- serves data stored locally in `diabolic_europe.json`
- streams live logs via Server-Sent Events (SSE)
- exposes JSON endpoints under `/api/` to browse events, launch scans and read statistics

No data is sent to external servers by the web panel itself.

---

## 5. Third-party services contacted by the tool

The tool directly contacts the sources it scrapes (media outlets, CERTs, official portals) and, for optional static charts, the `matplotlib` and `networkx` libraries run locally.

The web panel optionally loads map tiles from:
- **OpenStreetMap** — subject to the OpenStreetMap Foundation privacy policy
- **Esri** — subject to the Esri privacy policy
- **CartoDB** — subject to the CARTO privacy policy

When your browser loads map tiles, those providers receive your IP address and standard HTTP metadata, as with any website. If you want to avoid this, use the offline/dark carto layer or self-host tiles.

---

## 6. Your rights

Because the tool does not collect any personal data of its users, there is no user account, no profile and nothing to delete on the maintainer side. If you are a data subject regarding a news article collected from a public source, the removal request must be addressed to the original publisher (the source URL is stored with each event and shown in the UI as **"Confirmed by"**).

If you believe a specific event stored locally in your instance violates your rights, you can:
- remove it manually from `diabolic_europe.json`
- disable the source from the **Scan / Sources** tab
- run **Remove duplicates** and **Reset** from the UI

---

## 7. Data retention

Local data is kept **until you delete it**. There is no automatic expiration. You can:
- delete `diabolic_europe.json` at any time
- use the **Reset** button in the web panel
- disable or remove sources from the **Scan / Sources** tab

---

## 8. Security

- The tool runs locally and does not expose personal data.
- The web panel has **no authentication** — do not expose it publicly.
- No secrets, tokens or credentials are required to run the tool.
- Sources are contacted with rotating User-Agents and conservative retries to avoid abusive behaviour.

---

## 9. Children's privacy

The tool is not intended for use by children and does not knowingly collect data from anyone.

---

## 10. Changes to this policy

This policy may be updated to reflect changes in the tool. The date at the top of this file indicates the last update. The maintainers will not notify users individually because no personal data is collected.

---

## 11. Contact

For any question about this policy, open an issue on the GitHub repository or contact the maintainer through the contact information on the repository page.

---

## 12. Disclaimer

**DIABOLIC EUROPE** is provided **as is**, without warranty of any kind. The maintainers are not responsible for how third parties use the tool, for the accuracy of the collected data, or for any misuse. See the **LICENSE** (GPL-3.0-or-later) and the **Legal notice** section of the README for details.

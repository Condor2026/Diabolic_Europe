# Legal Notice and Ethical Guidelines — DIABOLIC EUROPE

## Nature of the tool

DIABOLIC EUROPE is a **passive, analytical OSINT** tool for studying public news about war, security, crime, street violence and cybercrime in Europe.

- It does **not** seek out or compile personal data about individuals.
- It does **not** conduct surveillance of individuals.
- It interacts with sources only through HTTP requests for public pages and feeds. It rotates User-Agent strings, retries failed requests and looks for moved URLs.
- It does **not** bypass logins, credentials or paywalls.

## Data processed

The tool stores public news metadata:

- Headline.
- Date.
- Source and link.
- Approximate location (city or country).
- Event type, category, severity and confidence.

It has no fields for names, addresses, phone numbers, emails or identifiers. However, **headlines and links may contain names or other personal data**.

## Regulatory compliance

- **GDPR and national data protection laws**: because headlines may contain personal data, these laws can apply. Whoever runs the tool is responsible for a lawful basis, retention, deletion requests and any sharing of the data.
- **Intellectual property**: full articles are not republished; only headlines, links and metadata are stored.

## Scraping

- By default `robots.txt` is **not** respected (inherited from v1). Enable it with `--robots` (recommended).
- Random delays and per-host rate limiting are applied.
- The user is responsible for complying with each source's terms of use.

## Audible alarm

The tool can sound a **siren** in the browser when it detects severe street violence, war or terrorism events. It can be stopped or muted from the dashboard.

## Official alerts

Official items (CERT-EU, ENISA, NCSC, BSI, INCIBE, Europol, NATO, Council of the EU) are shown as headlines linking to the issuing body. They are not an endorsement, an interpretation by this project or legal advice. This is **not** an emergency warning system: in an emergency call **112**.

## Disclaimer of liability

The tool is provided **"as is"**, with no guarantee of uninterrupted operation or data accuracy. News is classified automatically and may be wrong or incomplete. Anyone who adds harmful features (personal data collection, covert surveillance) is solely responsible for them.

## Ethical principles

- **Transparency**: open, auditable source code.
- **No surveillance**: no profiling of people.
- **Responsibility**: users are solely responsible for how they use the tool.

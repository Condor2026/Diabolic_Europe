# Contributing to DIABOLIC EUROPE

Thank you for your interest. Bug reports, sources, translations and code are welcome.

## Before you start

Read the [Code of Conduct](CODE_OF_CONDUCT.md) and the [Disclaimer](DISCLAIMER.md). For security problems, follow the [Security Policy](SECURITY.md).

## Reporting bugs

Open an issue with:

- Operating system and Python version.
- The command you ran.
- What you expected and what happened.
- Relevant lines of `diabolic_europe.log`, without personal data.

## Proposing sources

- Established media or official bodies.
- Publicly accessible, no paywall.
- No hate speech or propaganda outlets posing as news.
- Maximum 3 news sites per country.
- Include the country, language and RSS address if available.

## Improving keywords and translations

- Add real example headlines that should be accepted and rejected.
- Keywords are matched without accents, in lower case.
- Update all five languages when adding interface text.

## Code

1. Fork the repository.
2. Create a branch: `git checkout -b fix/short-description`.
3. Keep each change small and focused.
4. Check it: `python -m py_compile diabolic_europe_v4.py`, then try the menu and the dashboard.
5. Open a pull request explaining what changed and why.

## Not accepted

- Surveillance or profiling of people.
- Collection of personal data or credentials.
- Code that bypasses access controls.

## License

By contributing you agree that your work is licensed under GPL-3.0-or-later.

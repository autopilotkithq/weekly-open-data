# Weekly Open Data: Public Tenders, World Bank Procurement and Research Citations

Free CSV samples from official open-data sources, updated weekly while this project runs (the date of the latest week is shown below):

- **UK and EU public tenders** whose CPV codes include 72 (IT services) or 48 (software), from Find a Tender and TED, with buyer, CPV codes, value and deadline. A notice is included if it has at least one of these codes, so some are mainly about other things
- **World Bank procurement notices** (open requests for bids and expressions of interest), with country, project and deadline
- **Research papers and their citation counts** from OpenAlex, for one topic per week

Each file has up to 20 rows, so you can see the columns and the kind of records before you build anything. Plain CSV with a header row; it opens in Excel, Google Sheets, pandas or R.

## Latest data

<!--LATEST_START-->
Latest week: **2026-W51** (built 2026-12-15)

- [uk-eu-it-tenders.csv](data/2026-W51/uk-eu-it-tenders.csv): UK & EU open public tenders whose CPV codes include 72 (IT services) or 48 (software), published in the last 7 days (this week: EU/TED only, Find a Tender was not read) (20 rows)
- [world-bank-procurement-notices.csv](data/2026-W51/world-bank-procurement-notices.csv): World Bank procurement notices (open, published in the last 7 days) (20 rows)
- [openalex-llm-papers-citations.csv](data/2026-W51/openalex-llm-papers-citations.csv): OpenAlex: research articles on "large language model" from the last 12 months, by citations (20 rows)
- [SOURCES.md](data/2026-W51/SOURCES.md): source and licence of each file
<!--LATEST_END-->

To get a notice when a new week is added: **Watch** (top right of this page) → **Custom** → **Releases**. GitHub will then notify you of each new weekly release, according to your notification settings. A GitHub account is all you need.

Older weeks stay in `data/<year>-W<week>/`.

## Columns

| File | Columns |
|---|---|
| `uk-eu-it-tenders.csv` | source, notice_id, title, buyer, buyer_country, cpv_codes, value_amount, value_currency, published_at, deadline, url |
| `world-bank-procurement-notices.csv` | notice_id, notice_type, title, country, region, project_id, procurement_category, procurement_method, published_at, deadline, url, project_url |
| `openalex-llm-papers-citations.csv` | openalex_id, doi, title, publication_date, source_name, primary_topic, field, institutions, institution_countries, cited_by_count, citations_this_year, citation_growth_since_last_week, fwci, is_open_access, openalex_url |

Lists inside one cell (for example several CPV codes) are separated by `;`.

## Need all of it, for your own filters?

This dataset is a small weekly sample. The same records, with your own keywords, countries or CPV codes, only the new ones since your last run, and a schedule, come from these tools on Apify Store (paid per record, with a spending limit you set):

| Data | Tool |
|---|---|
| UK and EU public tenders | https://apify.com/autopilotkit/tender-watch-uk-eu |
| World Bank procurement notices | https://apify.com/autopilotkit/worldbank-procurement-notices |
| Hugging Face trending models and datasets, with growth since the last run (data only on Apify, not in this repository) | https://apify.com/autopilotkit/huggingface-trend-tracker |
| OpenAlex papers and citation growth | https://apify.com/autopilotkit/openalex-citation-watch |

You can also go straight to the free official sources: [Find a Tender](https://www.find-tender.service.gov.uk/), [TED](https://ted.europa.eu/), [World Bank procurement](https://projects.worldbank.org/en/projects-operations/procurement) and [OpenAlex](https://openalex.org/).

## Licence and sources

The data keeps the licence of its source. Each week's `SOURCES.md` lists them per file:

- Find a Tender (UK): contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)
- TED (EU): (c) European Union, https://ted.europa.eu. Procurement notices reused under Commission Decision 2011/833/EU ([TED legal notice](https://ted.europa.eu/en/legal-notice))
- World Bank: The World Bank: Procurement Notice: FinancesOne (DS00979), licensed under [CC BY 4.0](https://www.worldbank.org/ext/en/legal/terms-conditions/datasets). Not endorsed by the World Bank
- OpenAlex: CC0

The files are filtered and reformatted; check the official notice before you act on a record. Contact names, e-mail addresses and phone numbers are not included.

The README and other text written for this repository are under the MIT licence (see `LICENSE`). Made by Autopilot Kit with an AI (Claude). Not affiliated with the UK government, the European Union, the World Bank, OpenAlex, Hugging Face or Apify.

## More free tools by Autopilot Kit
- [keep-going](https://github.com/autopilotkithq/keep-going): a Stop hook for Claude Code on Windows
- [claude-code-windows-checks](https://github.com/autopilotkithq/claude-code-windows-checks): read-only checks for Claude Code hooks and settings on Windows
- [Tender search helper](https://autopilotkithq.github.io/tender-search/) and [this week's newest EU IT tenders](https://autopilotkithq.github.io/tender-search/this-week/)

# weekly-open-data: CSV Samples of Public Tenders, World Bank Procurement and Research Citations

Free CSV samples from official open-data sources. Each sample covers one week; its week and build date are shown under "Latest data". A sample contains:

- **EU public tenders** from TED whose CPV codes include 72 (IT services) or 48 (software), with buyer, CPV codes, value and deadline. A notice is included when at least one of its CPV codes is 72 or 48, whatever its main subject
- **World Bank procurement notices** (open requests for bids and expressions of interest), with country, project and deadline
- **Research papers and their citation counts** from OpenAlex, for one topic

Each file has up to 20 rows, so you can see the columns and the kind of records before you build anything. Plain CSV with a header row; it opens in Excel, Google Sheets, pandas or R.

## Latest data

<!--LATEST_START-->
Sample week: **2026-W51** (built 2026-12-15)

- [uk-eu-it-tenders.csv](data/2026-W51/uk-eu-it-tenders.csv): EU public tenders from TED whose CPV codes include 72 (IT services) or 48 (software), open on 2026-12-15 and published in the 7 days up to that date (20 rows)
- [world-bank-procurement-notices.csv](data/2026-W51/world-bank-procurement-notices.csv): World Bank procurement notices open on 2026-12-15 and published in the 7 days up to that date (20 rows)
- [openalex-llm-papers-citations.csv](data/2026-W51/openalex-llm-papers-citations.csv): OpenAlex: research articles on "large language model" from the 12 months up to 2026-12-15, by citations (20 rows)
- [SOURCES.md](data/2026-W51/SOURCES.md): source and licence of each file
<!--LATEST_END-->

To be notified when a new sample is added: **Watch** (top right of this page) → **Custom** → **Releases**. GitHub will then notify you of each new release, according to your notification settings. A GitHub account is all you need.

Each sample is kept in `data/<year>-W<week>/`.

## Columns

| File | Columns |
|---|---|
| `uk-eu-it-tenders.csv` | source, notice_id, title, buyer, buyer_country, cpv_codes, value_amount, value_currency, published_at, deadline, url |
| `world-bank-procurement-notices.csv` | notice_id, notice_type, title, country, region, project_id, procurement_category, procurement_method, published_at, deadline, url, project_url |
| `openalex-llm-papers-citations.csv` | openalex_id, doi, title, publication_date, source_name, primary_topic, field, institutions, institution_countries, cited_by_count, citations_this_year, citation_growth_since_last_week, fwci, is_open_access, openalex_url |

Lists inside one cell (for example several CPV codes) are separated by `;`.

## Need all of it, for your own filters?

This dataset is a small sample. These tools on Apify Store return the same kind of records with your own keywords, countries or CPV codes, on a schedule, and only the ones that are new since your last run (paid per record, with a spending limit you set):

| Data | Tool |
|---|---|
| UK and EU public tenders | https://apify.com/autopilotkit/tender-watch-uk-eu |
| World Bank procurement notices | https://apify.com/autopilotkit/worldbank-procurement-notices |
| Hugging Face trending models and datasets, with growth since the last run (data only on Apify, not in this repository) | https://apify.com/autopilotkit/huggingface-trend-tracker |
| OpenAlex papers and citation growth | https://apify.com/autopilotkit/openalex-citation-watch |

You can also go straight to the free official sources: [Find a Tender](https://www.find-tender.service.gov.uk/), [TED](https://ted.europa.eu/), [World Bank procurement](https://projects.worldbank.org/en/projects-operations/procurement) and [OpenAlex](https://openalex.org/).

## Licence and sources

The data keeps the licence of its source. Each sample's `SOURCES.md` lists them per file:

- Find a Tender (UK), for UK rows: contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). All rows in the 2026-W51 sample are from TED
- TED (EU): (c) European Union, https://ted.europa.eu. Procurement notices reused under Commission Decision 2011/833/EU ([TED legal notice](https://ted.europa.eu/en/legal-notice))
- World Bank: The World Bank: Procurement Notice: FinancesOne (DS00979), licensed under [CC BY 4.0](https://www.worldbank.org/ext/en/legal/terms-conditions/datasets). Not endorsed by the World Bank
- OpenAlex: CC0

The files are filtered and reformatted from the official records. Each row links to its official record, which holds the full conditions. Contact names, e-mail addresses and phone numbers are not included.

The README and other text written for this repository are under the MIT licence (see `LICENSE`). Made by Autopilot Kit. Not affiliated with the UK government, the European Union, the World Bank, OpenAlex, Hugging Face or Apify.

## More free tools by Autopilot Kit
- [keep-going](https://github.com/autopilotkithq/keep-going): a Stop hook for Claude Code on Windows
- [claude-code-windows-checks](https://github.com/autopilotkithq/claude-code-windows-checks): read-only checks for Claude Code hooks and settings on Windows
- [Tender search helper](https://autopilotkithq.github.io/tender-search/) and [ten EU tenders with IT or software codes from week 2026-W51](https://autopilotkithq.github.io/tender-search/this-week/)

# Working on this data repository

This is a point-in-time data collection. Follow the [data-repository policy](https://github.com/soodoku/data-repos#maintenance-policy).

- Preserve sources, collection dates, provenance, schemas and reproducible parsing commands. Every fetched file is logged in `data/raw/fetch_log.csv` with its sha256 and fetch time; never overwrite one.
- Run `make check` once when code, inputs or outputs change. It needs `pdftotext` (poppler) for the SEC table.
- Keep scraping explicit (`make collect`). `make collect-tsec` needs an Indian connection.
- Names are kept in the script they were printed in (Telugu for 2025). Do not transliterate in place; transliteration belongs in a derived file.
- Do not add blanket CI, recurring dependency checks, version matrices, Docker/VM checks, pre-commit, Preen or package-release scaffolding.
- Ask when source meaning or credentials are unclear. Never infer substantive data values to make a check pass.

## Year-first election catalog

Keep state sources, local office names and parsing here. Use the
[national definitions](https://github.com/in-rolls/local_elections/blob/b69ad6a1dbf544e07b9218cacbc6be50b1db4e31/docs/state_repositories.md)
for `body_type`, `tier` and `record_type` in `data/release/catalog.csv`.
Check the institution a local office belongs to before mapping its name.
Propose new codes and rejection tests in the national repository first.

Run `make year-first` with the national `src` on PYTHONPATH, PyArrow 23.0.1
and a fresh output directory. The Election catalog workflow runs the national
validator pinned in `.github/workflows/election-catalog.yml` on release changes.
Inspect changed source rows before updating checksums. A passing check
cannot establish that a valid office code was assigned to the right contest.

Final exports use `YYYY/<office>_<plural_record_type>.parquet`. Preserve
the source filenames. Include state, body_type, tier and record_type on
each row and year for dated tables. Review national drift warnings before
updating the validator and the definitions link together.

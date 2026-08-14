# ETF Ownership and the Korea Discount

Replication code for an empirical study of how the concentration of voting power
in institutional and foreign investors — driven by the rise of ETF and pension-based
indirect investment — relates to corporate ownership structure and firm valuation
in the Korean equity market (KOSPI 200).

> **Anonymized repository.** This repository is released for anonymous peer review.
> All author, institution, and location identifiers have been removed. Please do not
> add identifying information when opening issues or pull requests.

## Research question

As indirect investment through ETFs and pension funds grows, the voting rights of
millions of individual investors are concentrated in a small number of asset managers.
This study asks:

1. Does a lower controlling-owner stake coincide with higher institutional / foreign
   ownership? (Do institutions *fill the ownership gap*?)
2. Does that institutional concentration translate into firm-value discipline
   (i.e., does it relate to PBR / the Korea Discount)?

## Summary of findings

- **Owner stake → institutional concentration: strong and negative.** Where the
  controlling owner holds little, institutional and foreign investors hold more
  (Pearson r ≈ −0.48, p < 0.001). Institutions fill the ownership gap.
- **Institutional concentration → firm value (PBR): no effect.** The relationship is
  statistically insignificant across the raw PBR, log(PBR), Spearman rank, and the
  non-financial subsample. Valuation is dominated by profitability (ROE).
- **Interpretation.** Institutions fill the ownership gap with *capital* but not with
  *active voting* (manager opposition rate ≈ 8%, about one-third of the national
  pension fund's). This passive stewardship is consistent with a persistent Korea
  Discount channel.

## Data sources (all public)

| Source | Used for | Access |
|---|---|---|
| Financial Supervisory Service (FSS) press releases | Asset-manager proxy-voting statistics (time series) | Public |
| DART OpenAPI — largest-shareholder status (`hyslrSttus`) | Owner / related-party stake per firm | Free API key |
| DART OpenAPI — 5%+ bulk holdings (`majorstock`) | Institutional 5%+ ownership | Free API key |
| KRX Information Data System | Foreign ownership, market cap, PER/PBR/dividend yield | Public download |

The FSS figures are compiled from public press releases; each record carries a
`verified` flag and should be cross-checked against the original PDFs before citation.

## Repository structure

```
.
├── notebooks/
│   ├── 01_fss_voting_timeseries.ipynb   # Proxy-voting time series (FSS)
│   ├── 02_dart_ownership.ipynb          # Owner stake via DART (KOSPI 200)
│   ├── 03_holdings_matching.ipynb       # Owner stake vs institutional/foreign holdings
│   ├── 04_governance_firmvalue.ipynb    # Governance -> PBR, mediation analysis
│   └── 05_publication_outputs.ipynb     # Publication figures & tables
├── data/
│   ├── raw/         # Source files (KRX downloads; DART raw dumps are git-ignored)
│   └── processed/   # Cleaned, analysis-ready CSVs
├── figures/
│   └── pub/         # Publication figures (grayscale, 600 dpi, PNG)
├── tables/          # Publication tables (CSV + Markdown + LaTeX)
├── requirements.txt
└── README.md
```

## Reproduction

### 1. Environment

```bash
pip install -r requirements.txt
```

Core dependencies: `pandas`, `numpy`, `matplotlib`, `OpenDartReader`, `python-dotenv`.
Optional (used if present, with automatic fallback otherwise): `statsmodels`, `scipy`.

### 2. API key

Notebooks 02–03 use the DART OpenAPI. Create a free key at the DART open-data portal
and place it in a `.env` file at the project root:

```
DART_API_KEY=your_40_char_key
```

`.env` is git-ignored and must never be committed.

### 3. Constituent and market files

Because the exchange requires login for programmatic index access, the KOSPI 200
constituent list and market variables are provided as manual downloads placed in
`data/raw/`:

| File | Exchange screen |
|---|---|
| `kospi200_krx.csv` | Index constituents — KOSPI 200 |
| `krx_foreign.csv` | Foreign ownership by stock |
| `krx_pbr.csv` | PER / PBR / dividend yield |
| `krx_market.csv` *(optional)* | All-stock market snapshot (size control) |

The notebooks auto-detect these files and normalize varying column names and encodings.

### 4. Run order

Execute the notebooks in order (01 → 05). Notebooks reuse saved intermediate outputs,
so re-running is cheap; set the `REFETCH*` flags to force fresh API pulls. Each notebook
is a single self-contained cell.

## Method notes

- **Owner stake** is measured on a voting-share (common stock) basis from the
  largest-shareholder disclosure; preferred/other-class ratios use a different
  denominator and are not summed with common-stock ratios.
- **Institutional ownership** aggregates the latest 5%+ filing per reporter, classified
  via an inclusion/exclusion keyword scheme that separates institutions from
  owner-side entities (affiliates, individuals).
- **Mediation** (owner → institutional → PBR) uses Baron–Kenny paths with a
  bootstrap confidence interval for the indirect effect.
- **Robustness**: log(PBR), Spearman rank correlation, financial-sector split, and
  size (log market cap) controls.

## Reproducibility and limitations

- All figures and tables regenerate deterministically from the processed CSVs via
  notebook 05. The mediation bootstrap uses a fixed random seed.
- Owner-family aggregation may over- or under-state effective control under
  holding-company / cross-shareholding structures; this is noted as a limitation.
- Values reflect a single fiscal year and a cross-sectional design; extending to a
  panel requires only changing the year parameter and adding the corresponding files.

## License and attribution

Released for academic use. Underlying data remain the property of their respective
sources (FSS, KRX, DART). Data-source terms of use apply.

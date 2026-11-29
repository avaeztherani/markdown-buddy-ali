# Portfolio Statistics in R

> AI Assistance Declaration: I used ChatGPT (free tier) on 19 November 2026
> to outline and draft the README.md and to suggest R Markdown formatting.
> Prompts used: "Explain what sections a good GitHub README for an R data
> analysis project should include.", "Here's a summary of my R project:
> [summary]. Generate a professional README.md file using Markdown.",
> "Here's my R script description. Suggest Markdown formatting and code
> block examples." (full list in AI_Appendix.md). I verified outputs using
> Google Sheets (the mode example in portfolio_stats.Rmd), an independent
> check by knitting the .Rmd in RStudio and previewing the README on GitHub,
> and a self spot-check of every code block against portfolio_stats.R. All
> final calculations are done by myself. I am responsible for the accuracy
> and originality of this work.

> Loads daily prices for a five-stock portfolio and reports mean, median,
> mode, standard deviation and two moving averages for each symbol.

**Author:** Ali Vaez Therani
**Course:** BDA400 Data Science Tools and Techniques
**Repository:** `markdown-buddy-vaeztherani`

---

## 1. Overview

| Item        | Detail                                                         |
|-------------|----------------------------------------------------------------|
| Purpose     | First stage of a technical analysis project                    |
| Portfolio   | SBUX, UPS, FDX, ROK, HON (consumer, logistics, automation)     |
| Data source | Yahoo Finance via `quantmod::getSymbols()`                     |
| Output      | One statistics row per symbol                                  |

The portfolio follows the logistics and automation theme from my BDA300
capital investment case.

## 2. Repository structure

```
markdown-buddy-vaeztherani/
├── README.md
├── portfolio.txt          # symbols, one per line
├── portfolio_stats.R      # functions
├── portfolio_stats.Rmd    # documentation of portfolio_stats.R
└── Reflection.md
```

## 3. Installation

Requirements:

- R >= 4.3
- Packages: `quantmod`, `TTR`

```r
install.packages(c("quantmod", "TTR"))
```

## 4. Usage

```r
source("portfolio_stats.R")

stocks <- load_stock_data()            # reads portfolio.txt
result <- build_stats_table(stocks)

result$table                           # statistics, one row per symbol
attr(stocks, "failed")                 # symbols that did not download
```

## 5. Configuration

All settings sit in one list at the top of `portfolio_stats.R`:

```r
config <- list(
  portfolio_file = "portfolio.txt",
  from           = "2024-01-01",
  to             = "2025-10-31",
  ma_short       = 10,
  ma_long        = 30
)
```

## 6. Output

| Column      | Description                                      |
|-------------|--------------------------------------------------|
| `Symbol`    | Ticker                                           |
| `N`         | Trading days loaded                              |
| `Mean`      | Mean close                                       |
| `Median`    | Median close                                     |
| `Mode`      | Most frequent close, prices grouped in 0.50 steps|
| `SD`        | Sample standard deviation of close               |
| `MA_short`  | Latest 10-day simple moving average              |
| `MA_long`   | Latest 30-day simple moving average              |
| `Trend`     | Short MA above or below long MA                  |

## 7. License

Released under the MIT License.

---

## AI Assistance Disclosure

| Field          | Detail |
|----------------|--------|
| Tool           | ChatGPT (free tier) |
| Date           | 19 November 2026 |
| Main prompts   | 1. "Explain what sections a good GitHub README for an R data analysis project should include." 2. "Here's a summary of my R project: [summary]. Generate a professional README.md file using Markdown." 3. "Add sections for Installation, Example Code, and License. Keep tone concise and professional." 4. "Review the Markdown for syntax errors and suggest 2 improvements for clarity." |
| Changes made   | Replaced the generic `my_function()` example with the real function names. Added the Configuration and Output sections. Removed a "Badges" line pointing to a CI service I do not use. Numbered the sections for easier reference. |
| Verification   | GitHub preview (tables, code blocks, tree), section comparison with `tidyverse/readr`. |

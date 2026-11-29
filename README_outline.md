# README Outline (Step 1 output)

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

Reference README used for the verification check: `tidyverse/readr`.

| # | Section                 | Purpose                                   | In readr README? |
|---|-------------------------|-------------------------------------------|------------------|
| 1 | Title + summary         | What the project is, in one line          | Yes              |
| 2 | Overview                | Scope and portfolio                       | Yes              |
| 3 | Repository structure    | File list                                 | No (added)       |
| 4 | Installation            | R version, packages                       | Yes              |
| 5 | Usage                   | Minimal working example                   | Yes              |
| 6 | Configuration           | Dates and MA lengths in one list          | No (added)       |
| 7 | Output                  | Columns returned                          | No (added)       |
| 8 | License                 | Terms                                     | Yes (badge)      |
| 9 | AI Assistance Disclosure| Tool, prompts, edits                      | No (course rule) |

Result: 5 of my 9 sections match the readr README. The 4 extra sections are
specific to this project or required by the course.

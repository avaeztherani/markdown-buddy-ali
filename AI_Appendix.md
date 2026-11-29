# Appendix: AI Prompts and Key Responses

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

| Field   | Value |
|---------|-------|
| Tool    | ChatGPT (free tier) |
| Date    | 19 November 2026 |
| Student | Ali Vaez Therani |

## Step 1. README structure

| # | Type | Prompt | Key response |
|---|------|--------|--------------|
| 1 | Seed | "Explain what sections a good GitHub README for an R data analysis project should include." | Ten sections: title, badges, overview, installation, usage, data, structure, testing, contributing, license. |
| 2 | Refinement | "Revise the sections list so it's concise and uses Markdown headers and bullet formatting." | Seven `##` sections with one bullet each. |
| 3 | Critique | "Check the Markdown syntax for correctness and readability." | Valid. Suggested consistent header levels. |

## Step 2. README draft

| # | Type | Prompt | Key response |
|---|------|--------|--------------|
| 4 | Seed | "Here's a summary of my R project: R script that reads five stock symbols from portfolio.txt, downloads daily prices with quantmod and returns mean, median, mode, SD, a 10-day and a 30-day moving average per stock. Generate a professional README.md file using Markdown." | Full README with a CI badge and a `my_function()` example. |
| 5 | Refinement | "Add sections for Installation, Example Code, and License. Keep tone concise and professional." | Added the three sections. |
| 6 | Critique | "Review the Markdown for syntax errors and suggest 2 improvements for clarity." | (1) add a repository tree, (2) put output columns in a table. Both applied. |

## Step 3. R Markdown

| # | Type | Prompt | Key response |
|---|------|--------|--------------|
| 7 | Seed | "Here's my R script description. Suggest Markdown formatting and code block examples." | YAML header with `toc`, chunks per function. |
| 8 | Refinement | "Add syntax highlighting and improve section organization (e.g., # Purpose, ## Inputs, ## Outputs)." | `highlight: kate`, `number_sections: true`, Purpose / Inputs / Outputs layout. |
| 9 | Critique | "Is the Markdown consistent with RMarkdown best practices?" | Name chunks, setup chunk for options, `eval = FALSE` for network code. Applied. |

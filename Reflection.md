# Reflection | Assignment 1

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

**Ali Vaez Therani | BDA400**

## Q1. How did AI support the documentation workflow?

ChatGPT handled the structure quickly. The first answer listed ten sections.
After the refinement prompt it returned a concise outline with headers,
which I then checked against the `tidyverse/readr` README. Five of my nine
sections matched readr directly. The README draft was well formatted, and
the critique prompt was useful: its two suggestions were a repository tree
and a table for the output columns, and both made the README easier to
scan. The weak point was the example code. It used a placeholder called
`my_function()` because it did not know my function names, so that section
had to be rewritten completely.

## Q2. What did you verify, and what did you change?

Verification steps:

1. Ran every code block from the README in RStudio. The placeholder example
   failed, as expected, and was replaced.
2. Previewed the README on GitHub. Tables, the folder tree and code blocks
   rendered correctly.
3. Knitted `portfolio_stats.Rmd` in RStudio. The first knit stopped on the
   download chunk because there was no connection, so I set those chunks to
   `eval = FALSE` and kept one chunk that runs on example numbers.

I also removed a CI badge ChatGPT added. It linked to a build service that
this project does not use, so it would have shown a broken image.

## Q3. What ethical practices did you apply?

- **Attribution:** the disclosure table names the tool, date, prompts and
  every change I made.
- **Validation:** no AI output went into the repository without being run or
  previewed.
- **Privacy:** prompts only described the project. No personal or company
  data was pasted.
- **Responsibility:** the final README is mine. If a reader copies an
  example and it fails, that is my error, not the tool's, so checking is part
  of the job.

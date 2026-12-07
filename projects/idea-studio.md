# Idea Studio

**Stage:** Local browser prototype

Idea Studio is a small tool I built to capture ideas before they need a category or a project plan. I also use it to practice AI-assisted development, Git version control, and adding features on separate branches.

## What works locally

- V1.0 supports creating, editing, and deleting timestamped plain-text notes. Notes appear newest first and persist in the same browser using local storage.
- The V1.1 experiment adds live, case-insensitive search across note text, with a match count and an empty state when a query returns no results.

The app uses plain HTML, CSS, and JavaScript. V1.0 is on `main`, and search was developed on `experiment/v1.1-search`.

## Search demo

![Idea Studio showing two sample notes that match a search](../assets/idea-studio-search.png)

V1.1 running locally with sample notes. An isolated browser test also verified that notes persisted after a restart.

[Back to the portfolio](../README.md)

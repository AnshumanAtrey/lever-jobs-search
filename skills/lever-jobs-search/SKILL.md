---
name: lever-jobs-search
description: "Use when the user wants to find jobs on Lever. Runs the Lever Jobs Scraper & API - Salary, Remote, Last 24 Hours Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Lever Jobs Scraper & API - Salary, Remote, Last 24 Hours

Search 2,300+ companies hiring on Lever in one run: job titles, salary ranges with pay period, locations, remote work and posting dates. No login or key.

Follow this plan. It is the README prompt, in the user's words:

> Find me jobs on Lever with Lever Jobs (anshumanatrey/lever-jobs-search).
> 1. Read my resume closely. Write out the job titles I fit, 5 to 10 search terms (titles and their synonyms), the cities or countries I want, remote or onsite, and full-time, part-time or contract. Ask about anything unclear, then wait for my OK.
> 2. After my OK, run ONE search with all the terms together, posted in the last 30 days, up to 100 jobs. No test runs, no repeats.
> 3. Fetch every job the run returns, not just the first page, and show them all: I pay for each one. Rank them by fit with my resume, best first: title, company, location, remote or onsite, salary if listed, date posted, apply link, and one line on why it fits.

## Using the tool

- The `lever-jobs-search` MCP server (`https://mcp.apify.com?tools=anshumanatrey/lever-jobs-search`) runs the Apify actor `anshumanatrey/lever-jobs-search`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: Pay per event: $2.20 per 1,000 jobs, or $2.30 per 1,000 with full details, plus $0.01 per run at the default 2 GB of memory.
- No Apify account yet: https://apify.com/anshumanatrey/lever-jobs-search?fpr=free-access (Try for free: $5 of free usage every month, no card).

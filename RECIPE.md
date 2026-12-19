# Recipe

Written from what actually ran on 18 Dec 2026, including what failed. Total data cost was about 5.50 USD. Almost all of it was step 2 of file 2.

Every call went through one data marketplace (treg) from an agent. The endpoint names below are its names. Any provider with the same data works.

## File 1: who already backs your work

1. Read the client list from the Holdex homepage. A plain fetch could not reach holdex.io from the agent's sandbox, so the page was read with a scraping endpoint (`treg.web.extract`, under a tenth of a cent a page).
2. For each client domain, pull funding rounds with investors.
   - `aviato.companies.funding_rounds`, 1 cent a call. Cheap but not reliable. It missed Kenetic, HashKey and Hex Trust on Clearpool and merged rounds on Hex Trust.
   - `fundable.companies.deals`, 6 cents a row. Each row carries a summary of the announcement and a link to the article. This became the source of record.
3. Count an investor only when a linked article backs it. Investors that appear in the cheap source alone are marked "Not confirmed".
4. Merge renamed firms by hand (Sino Global Capital is Ryze Labs, Genesis Block Ventures is GBV Capital).
5. Group by investor, count clients, sort.

Cost: about 55 cents.

What to fix next time: Lumiere and Finoverse returned nothing. Start from a confirmed domain for each client.

## File 2: what they funded lately

1. Take every investor with two or more clients from file 1, plus the investors of single clients that are still active (MH Ventures, Ripple, Laser Digital, Animoca Brands). 11 in total.
2. Pull each one's newest deals by domain with `fundable.investors.deals`, newest first, 8 rows each. 6 cents a row, about 4.90 USD. This is the expensive step. The plan said 15 rows each. The budget said 8.
3. Drop anything dated before 18 Jun 2026.
4. Keep AI, fintech and digital asset infrastructure. Drop gaming, meme tokens and rows with a date that does not match the linked article.
5. For each company left, a research agent looked for: the company domain, a named CTO or head of engineering, open engineering jobs, and a named person at the investor. It used web search, the company site, the press release and a free jobs lookup (`treg.companies.jobs:free`).

What failed:

- Most of these companies are a few months old and have no team page and no careers page. The jobs lookup returned nothing for the six domains tried. The "stale job" flag could not be set for anyone.
- Seven of the 18 companies got a full look. Seven got one search and one press release read. Four were not looked at.
- Press releases quote the lead investor. When the investor from file 1 only took part, nobody from that firm is named.
- `aviato.companies.outbound_investments` (1 cent) returns an investor's deals unsorted, so it was not used.

## File 3: the 109

1. Pull reactions on the post with `harvestapi.linkedin.post.reactions`. Input is the post URL and a page number. 100 a page in theory, 50 in practice, so 3 pages. A tenth of a cent a page.
2. Pull comments with `treg.linkedin.post.comments`. It returned 9 of 23 and has no next page.
3. Sort people by their LinkedIn headline into: existing client, founder or C-level at an AI or fintech company, possible referral partner, everyone else. This was done by reading, not by a rule.

Cost: under half a cent.

What was skipped: the plan said to keep only funded companies. Funding was not checked for anyone in file 3. To add it, resolve each company to a domain and run step 2 of file 1 on it, at 1 to 6 cents a company.

## Checking the links

Every source link was loaded once through the scraping endpoint on 19 Dec 2026, about 5 cents in total. One was dead (a deals tracker page that redirected to a different deal) and was swapped for the investor's own press release. This checks that a page loads. It does not check every investor name against the page.

## Rerunning it

- File 1 when the client list changes.
- File 2 monthly. It is the one that goes stale. To cut the cost, pull 3 rows per investor and stop at the first row you have already seen.
- File 3 on any post that does well. It costs nothing worth counting.

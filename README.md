# NL PR waiting times

How long the IND takes to decide on Dutch permanent residence applications, based on dates people shared in an r/Netherlands Reddit thread.

- `index.html` is the page (English/Turkish).
- `data.json` holds the rows. Dates are `YYYY-MM-DD`, or `YYYY-MM` when only the month was given.

Entry fields: `submitted`, `timing` (`before`/`after`/`on` the 5-year mark), `amount` (list of `[n, "day"|"week"|"month"|"year"]`, optional), `approx` (optional), `decided` (null while waiting), `success` (true/false/null), `type` (`nl`/`eu`, optional), `id` (Reddit comment id; the page links to the comment).

No usernames are stored here. The id → username map used when updating the data lives only on the maintainer's computer in `keys.json`, which is git-ignored and must never be committed.

Reddit closed its public API to new apps on 31 October 2026, so the data is updated by hand, not scraped.

# Experiment Data

Store only non-sensitive, aggregated channel and video-level measurements needed to evaluate experiments.

Recommended files:

- `<experiment-id>-baseline.csv`
- `<experiment-id>-daily.csv`
- `<experiment-id>-results.md`

Every dataset should include:

- experiment ID;
- video ID;
- metric / unit;
- reporting start and exclusive end dates;
- traffic source where available;
- impressions / views / sample size;
- retrieval timestamp;
- data source and known caveats.

Do not store credentials, tokens, private viewer identities, email addresses, or other personal audience data. Avoid raw comment exports unless separately necessary and reviewed.

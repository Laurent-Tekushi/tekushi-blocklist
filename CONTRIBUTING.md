# Contributing

Thanks for helping keep the Tekushi Blocklist accurate.

## Inclusion policy

An entry gets in only if it is a live threat that passes every rule in [What gets in](README.md#what-gets-in):
dangerous (scam and fraud, phishing and malware, illegal pharmacies), backed by evidence anyone can check (a
regulator or government warning, abuse.ch with strong confidence, or a brand imitation detected by Tekushi), still
online at the last check, and never on our allowlist, in the global top 50,000 or a whole shared platform.
How we measure our own accuracy: [tekushi.com/accuracy](https://www.tekushi.com/accuracy).

## Reporting a false positive

Open a [false positive request](../../issues/new?template=false_positive.yml) or ask for a review at
[tekushi.com/review](https://www.tekushi.com/review). Removal is free and depends only on the evidence. We reply
within 2 working days; an entry that is no longer a threat leaves the list at the next daily update, and the
day's commit message counts what was removed.

## Reporting a missing threat

Open a [missing threat report](../../issues/new?template=missing_threat.yml) with the link defanged
(`example[.]com`), or use [tekushi.com/report-a-link](https://www.tekushi.com/report-a-link). Every report is
checked before anything is added.

## Pull requests

The files are rebuilt every day from Tekushi's data, so pull requests that edit them would be overwritten.
Please open an issue instead.

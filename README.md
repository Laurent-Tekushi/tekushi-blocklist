# Tekushi Blocklist

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25786019.svg)](https://doi.org/10.5281/zenodo.25786019)

**A free list of live, high-confidence dangerous domains and URLs: scam sites, phishing, malware and fake pharmacies.** Updated every day. Every entry is re-checked before each update, so dead entries drop off.

By [Tekushi](https://www.tekushi.com), the online safety lab. More at **[tekushi.com/blocklist](https://www.tekushi.com/blocklist)**.

## Files

| File | Format | Use it in |
|---|---|---|
| [`domains.txt`](domains.txt) | one domain per line | DNS filters, firewalls, Pi-hole, AdGuard Home, NextDNS, scripts |
| [`hosts.txt`](hosts.txt) | `0.0.0.0 domain` | a hosts file, Pi-hole |
| [`adblock.txt`](adblock.txt) | `\|\|domain^` | uBlock Origin, AdGuard, Adblock Plus |
| [`urls.txt`](urls.txt) | one URL per line | proxies, email gateways, URL filters |
| [`blocklist.csv`](blocklist.csv) | entry, type, risk, exploit, evidence (who named it, or the brand it imitates), first seen, last checked | analysis, checking a report |

Raw links to subscribe to (they always point to the latest version):

```
https://raw.githubusercontent.com/Laurent-Tekushi/tekushi-blocklist/main/domains.txt
https://raw.githubusercontent.com/Laurent-Tekushi/tekushi-blocklist/main/hosts.txt
https://raw.githubusercontent.com/Laurent-Tekushi/tekushi-blocklist/main/adblock.txt
https://raw.githubusercontent.com/Laurent-Tekushi/tekushi-blocklist/main/urls.txt
```

### How to add it

- **Pi-hole:** Adlists → add the `hosts.txt` or `domains.txt` raw link → update Gravity.
- **AdGuard Home:** Filters → DNS blocklists → Add blocklist → Add a custom list → the `adblock.txt` raw link.
- **uBlock Origin:** Dashboard → Filter lists → Import → the `adblock.txt` raw link.
- **NextDNS / other DNS filters:** add `domains.txt` where the service accepts custom lists.

## What gets in

Only live threats that pass all of these:

1. **Dangerous:** scams and fraud, phishing and malware, or illegal pharmacies and products with hidden drug ingredients.
2. **Evidence anyone can check**, at least one of:
   - flagged by a regulator or government (for example the US SEC, FDA, DOJ, OFAC, or France's AMF);
   - listed as malware infrastructure by abuse.ch with strong confidence;
   - detected by Tekushi as an imitation of a known brand (lookalike domains, fake login pages).
3. **Still online** at the last check, from public DNS resolvers.
4. **Never** a domain on Tekushi's allowlist of known legitimate sites, a domain in the global top 50,000, a whole website builder or free host (a scam on `example.vercel.app` is listed, never `vercel.app`), or security-research infrastructure.

The list holds the highest-confidence entries, up to 2,000 for now. It is not complete: not being on it doesn't mean a site is safe. Check any link at [tekushi.com/check](https://www.tekushi.com/check).

## Removal

Think an entry is wrong, or the site has been cleaned up? **Open a [false positive request](../../issues/new?template=false_positive.yml)**, or **[ask for a review](https://www.tekushi.com/review)** on our website. Removal is free and depends only on the evidence. We reply within 2 working days, and an entry that is no longer a threat leaves the list at the next daily update; each day's commit message counts what was added and removed.

How often we're wrong, what every entry rests on and how often we re-check: **[tekushi.com/accuracy](https://www.tekushi.com/accuracy)**. Found a site that should be on the list? [Report it](../../issues/new?template=missing_threat.yml) (defanged, please). More in [CONTRIBUTING](CONTRIBUTING.md).

## By the numbers

On 30 December 2026: 1,411 domains. By evidence: 733 phishing pages and brand imitations detected by Tekushi (every brand imitation names the brand and shows it, or a login form, on its own page), 596 named by a regulator or government (US SEC, FDA, DOJ, OFAC, France's AMF), 103 malware hosts listed by abuse.ch. The `evidence` column of `blocklist.csv` says which, for every entry.

On 30 December 2026 we also removed about 1,000 brand imitations that rested on a lookalike name alone, after the HaGeZi maintainer found genuine sites among them ([#13094](https://github.com/hagezi/dns-blocklists/issues/13094)). Found a wrong entry? Open an issue: we look at every one the same day.

## Cite

Each month's version is archived on Zenodo. To cite the list (this DOI always points to the latest version): Tekushi (2026). *Tekushi Blocklist*. Zenodo. https://doi.org/10.5281/zenodo.25786019

## Licence and sources

The list is released under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**: use it anywhere, including commercially, with credit to **Tekushi (https://www.tekushi.com)**.

It is built from Tekushi's own detections and from sources that allow redistribution: abuse.ch ThreatFox and URLhaus (CC0), US government data (public domain: SEC, FDA, DOJ, OFAC) and the Autorité des marchés financiers (France, Licence Ouverte 2.0). These sources don't endorse Tekushi or this list. The full notice is in [NOTICE](NOTICE), the licence in [LICENSE](LICENSE).

## Need more?

This list is a free, high-confidence part of Tekushi's data. The full data (every live threat with its risk, exploit, platform and live status, filtered your way, by file or API, or in an AI assistant through MCP) is at [tekushi.com/how-it-works](https://www.tekushi.com/how-it-works): $0.10 per live threat, clean URLs and taken-down threats free.

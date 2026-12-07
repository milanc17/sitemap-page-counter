# Sitemap page counter

Counts the pages a website lists in its sitemaps, as a rough measure of how much
website a team has to manage. Compare a company with a few industry peers.

Python 3.9+, standard library only. Built with AI help (Claude).

## Run

```bash
python3 count_pages.py company.com peer1.com peer2.com peer3.com
python3 count_pages.py --selftest
```

## Example output (real run)

```
domain,pages,status,sitemaps_read,sitemaps_failed,checked
framer.com,56321,ok,15,0,2026-12-07
python.org,,unknown,0,1,2026-12-07
```

## Reading the result

| status | meaning |
|---|---|
| `ok` | Every sitemap found was read |
| `partial` | A sitemap failed or the limit was hit, so the count is a minimum |
| `unknown` | No readable sitemap. Not the same as zero pages |

## Limits

- It counts listed URLs only. Pages and subdomains left out of the sitemaps are missed.
- A high count can come from marketplace listings or product catalogs rather than
  pages a marketing team edits. Check what is behind a big number.

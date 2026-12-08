# YYYY-NNN: Plain title

| Field | Value |
|---|---|
| ID | YYYY-NNN. The reporters' own item numbers, for example "F1 in whyKusanagi's report of YYYY-MM-DD". |
| CVE | CVE-YYYY-NNNNN, or "requested from <CNA>, not assigned", or "not requested" |
| Reported by | Handle, YYYY-MM-DD |
| Confirmed by | Handle, YYYY-MM-DD, and how. Remove the row if no one else checked it. |
| Affected versions | The builds tested, then the builds not tested |
| Fixed version | Version and release date, or "not fixed" |
| CWE | CWE-NNN (official name) |
| Severity | Score and rating (CVSS-B or CVSS-BT), then the vector in backticks and what it covers. Otherwise "Not scored" and the reason. |
| Status on <latest build tested> | Fixed, partly fixed, contained or open. Who re-tested it and when. The other reporter's published status, if any. |

## Summary

Two to four sentences for a player: what is wrong, what an attacker can do with it, and whether a fix has shipped.

## Who is affected

Products, builds and platforms. What an attacker needs. What was not tested.

## What to do

Steps a player can follow, in order. Say what each step does not cover.

## Details

Only for parts that are fixed in a build players have, and confirmed by a re-test: the cause, the test and the re-tests.

For parts without a fix, one sentence: "Technical details are withheld until <vendor> ships a fix and a re-test confirms it."

## Vendor timeline

Dates are UTC.

- YYYY-MM-DD: one event per line. State the vendor's answers as facts. Write "no response from vendor" where none came.
- YYYY-MM-DD: this advisory is published.

## Credit

Found and reported by <handle> (Colony Labs). Confirmed by <handle> (Colony Labs), and how. Who re-tested which builds.

## References

- Public write-ups and the reporters' public reports
- Vendor notices, with their URLs
- Technical sources
- MITRE, CWE-NNN: https://cwe.mitre.org/data/definitions/NNN.html
- Related: other pages in this repository

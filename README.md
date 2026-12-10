# Colony Labs advisories

Colony Labs is MotherSphere and whyKusanagi, two independent security researchers. This repository holds the advisories we publish after we have reported a flaw to the vendor.

We audited the NIKKE PC launcher together: each advisory from 2026-001 to 2026-010 was reported by one of us and confirmed, in full or in part, by the other, as its page states. whyKusanagi has not reviewed 2026-012 or 2026-013.

## Scope

The advisories cover the NIKKE PC launcher for Windows by Level Infinite (Proxima Beta). MotherSphere reported A1 on 2026-11-10, in an addendum to whyKusanagi's report of 2026-11-08. Both went to Level Infinite and Tencent Security Response Center, with copies to national CERTs. The advisory for A1, 2026-009, was published on 2026-12-08, the disclosure date set in the addendum. whyKusanagi's own findings (F1 to F11) are published in [the disclosure of 2026-12-08](https://yap.whykusanagi.xyz/p/2026-12-08-nikke-launcher-disclosure); their pages are 2026-001 to 2026-008 and 2026-010. MotherSphere reported two more findings, 2026-012 and 2026-013, on 2026-11-14, to the same recipients. Their pages were published on 2026-12-14, the disclosure date set in that report.

The latest launcher build we re-tested is 0.0.6.904, released on 2026-11-26. Build 0.0.6.905, installed on a player PC on 2026-11-28, has the same launcher files with a new version number, so the status below also applies to it. Pages for findings without a fix give the status and protective steps only. Their technical details stay withheld until Level Infinite ships a fix and a re-test confirms it. See [DISCLOSURE.md](DISCLOSURE.md) for the policy.

The severity column shows the CVSS 4.0 score from the page, for the builds named in parentheses.

| ID | Title | Reported and confirmed by | Severity (CVSS 4.0) | Status on 0.0.6.904 and 0.0.6.905 | CVE |
|---|---|---|---|---|---|
| [2026-001](advisories/2026-001.md) | Launcher network library accepted invalid TLS certificates | whyKusanagi (F1), confirmed by MotherSphere | 6.3 Medium | Fixed since 0.0.6.858 (global launcher; HMT and Google Play Games builds not checked) | requested from SingCERT, not assigned |
| [2026-002](advisories/2026-002.md) | Update check follows redirects to other hosts | whyKusanagi (F8), confirmed by MotherSphere | Not scored | Open | requested from SingCERT, not assigned |
| [2026-003](advisories/2026-003.md) | NIKKE PC launcher runs downloaded code without an integrity check | whyKusanagi (F2, F9), confirmed by MotherSphere | 9.0 Critical (builds in use during the incident) | Contained, not fixed | requested from SingCERT, not assigned |
| [2026-004](advisories/2026-004.md) | Web content in the launcher can make it download files from other servers | whyKusanagi (F3), confirmed by MotherSphere | 9.0 Critical (builds in use during the incident) | Contained, not fixed | requested from SingCERT, not assigned |
| [2026-005](advisories/2026-005.md) | Embedded browser built on Chromium 94 from 2021 | whyKusanagi (F4), confirmed by MotherSphere | 9.0 Critical (0.0.6.841, in a chain with 2026-006) | Partly fixed: launcher fixed, game client still on Chromium 94 | not requested |
| [2026-006](advisories/2026-006.md) | Launcher browser ran without a sandbox, and its network service still does | whyKusanagi (F5), confirmed by MotherSphere | 9.0 Critical (0.0.6.841, in a chain with 2026-005; not scored on its own) | Partly fixed: renderers sandboxed, network service not | not requested |
| [2026-007](advisories/2026-007.md) | NIKKE PC launcher runs as administrator | whyKusanagi (F6), confirmed by MotherSphere | Not scored on its own | Open | not requested |
| [2026-008](advisories/2026-008.md) | NIKKE install folder writable by standard users | whyKusanagi (F7), confirmed by MotherSphere | 4.8 Medium | Open (re-tested on 0.0.6.905, 2026-12-07) | requested from SingCERT, not assigned |
| [2026-009](advisories/2026-009.md) | NIKKE launcher JavaScript bridge exposes native launcher functions to web page scripts | MotherSphere (A1), confirmed by whyKusanagi | 9.0 Critical (builds in use during the incident) | Partly fixed, no fixed version | requested from SingCERT, not assigned |
| [2026-010](advisories/2026-010.md) | No known integrity check on the launcher's interface scripts | whyKusanagi (F10, F11), confirmed in part by MotherSphere | Not scored | Open, not re-tested on 0.0.6.904 | not requested |
| [2026-012](advisories/2026-012.md) | Launcher download program accepted invalid TLS certificates, partly fixed in 0.0.6.904 | MotherSphere, not reviewed by whyKusanagi | 6.3 Medium (0.0.6.858) | Partly fixed, no fixed version | requested from SingCERT, not assigned |
| [2026-013](advisories/2026-013.md) | Launcher crash reporter accepted invalid TLS certificates | MotherSphere, not reviewed by whyKusanagi | 6.3 Medium (0.0.6.858) | Fixed in 0.0.6.904, according to MotherSphere's re-test under Wine; Level Infinite has not confirmed the fix | requested from SingCERT, not assigned |

## If you play NIKKE on PC

1. If you opened the launcher between 2026-09-27 and 2026-11-04, or later without deleting its cache, check your PC for the attacker's remote-control program (the "agent") before you open the launcher again. [NIKKE Launcher Check](https://github.com/MotherSphere/NIKKE-Launcher-Check) does this on Windows, Linux and macOS and only reads files. If the agent ran, follow "If you are infected" in the [incident write-up](https://gist.github.com/MotherSphere/d6c049a09ba8ac3085c51ee9df24a4e5#if-you-are-infected).
2. Then delete the launcher cache, `%APPDATA%\nikke_launcher\tbs_cache` (`nikke_launcher_hmt` for the HMT launcher, `nikke_launcher_google` for the Google Play Games build). It can still hold the modified files from the incident.
3. Start the launcher on a network you trust, not on public Wi-Fi, and let it update itself ([2026-012](advisories/2026-012.md)). 0.0.6.904 fixes part of [2026-009](advisories/2026-009.md), and no build fixes all of it. Install, update and repair the game on a network you trust too.
4. Keep User Account Control on, and close the launcher when you are not playing. In the incident, the agent took commands only while the launcher was open.
5. On Windows, you can block the launcher's built-in browser, `tbs_browser.exe`, in the firewall. The steps and their limits are on [2026-009](advisories/2026-009.md).
6. Get the launcher only from Level Infinite's official site. Do not run fix tools or commands that other people post.

## Verifying these files

Each page in `advisories/` comes with a detached OpenPGP signature in a file of the same name with `.asc` added. The signatures are made with these keys:

- MotherSphere: `AE58 84DC 6943 0793 D228 9764 FCA0 D446 9593 62B0`
- whyKusanagi: `9404 90EF 09DA 3132 2BF7 FD83 8758 49AB 1D54 1C55`

To check a page, from the root of a clone of this repository:

```
curl -s https://github.com/MotherSphere.gpg | gpg --import
curl -s https://github.com/whykusanagi.gpg | gpg --import
gpg --verify advisories/2026-009.md.asc advisories/2026-009.md
```

gpg must report a good signature. To check the key whatever your gpg language or trust settings, run `gpg --status-fd 1 --verify advisories/2026-009.md.asc advisories/2026-009.md | grep VALIDSIG`. The last field must be `AE5884DC69430793D2289764FCA0D446959362B0` or `940490EF09DA31322BF7FD83875849AB1D541C55`. github.com/MotherSphere.gpg also serves a second key, which is not used for these files.

## Contact

Reach us through our GitHub profiles: [MotherSphere](https://github.com/MotherSphere) and [whyKusanagi](https://github.com/whykusanagi).

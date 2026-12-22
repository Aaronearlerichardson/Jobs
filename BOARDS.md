# Board health

_4/6 platforms healthy · checked 2026-12-22 14:16 UTC · [how this works](tools/check_boards.py)_

One request per platform against a public sample board, with the keyword filter widened so the number reflects the BOARD rather than any particular search profile.

| | Platform | Sample board | Postings | Detail |
|---|---|---|---:|---|
| ✅ | `ashby` | Vanta | 39 | ok |
| ✅ | `bamboohr` | EMS Biomedical | 116 | ok |
| ✅ | `greenhouse` | Databricks | 726 | ok |
| ✅ | `rippling` | Blackrock Neurotech | 7 | ok |
| ⚠️ | `kula` | Precision Neuroscience | 0 | reachable but returned 0 (floor 1) |
| ❌ | `lever` | Veeva | 0 | [robots] https://api.lever.co: unreachable (ReadTimeout); proceeding without restrictions [!] Lever Veeva: HTTPSConnectionPool(host='api.lever.co', port=443): R |

**✅ ok** — endpoint alive, response parsed, postings returned.  
**⚠️ degraded** — reachable and parsed, but fewer postings than expected: an empty board, or a silent shape change worth checking.  
**🚧 blocked** — rate-limited or challenged (commonly a CI runner's IP). Says nothing about the parser.  
**❌ broken** — 4xx/5xx or an exception: a real failure.

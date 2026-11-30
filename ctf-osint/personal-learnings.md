# Personal verified challenge learnings

> Execution guard: historical examples are knowledge, not target authorization. Instance-only scope and the rules in ../docs/SCOPE.md and ../docs/WORKFLOW.md take precedence. Public-source research only; do not actively test discovered infrastructure.

Read only sections matching current evidence.

## Local Learnings Appended 2026-11-30 (Curtin CTF 2026 team writeup review)

- **Repair malformed share links:** A Google Drive link missing a path segment (e.g. `/drive/`) can be fixed by hand. Read file *descriptions* and metadata in the Drive viewer, not just the image; an encoded string there pointed to a paste. Weak paste passwords are sometimes literally `password`.
- **FCC internal-photo fingerprint:** Opened electronics on a blue mat with rulers is the FCC internal-photo style. Decode the description into search facets (product line, defunct company, "someone kept records" = FCC), identify the company, search `fccid.io` by grantee code, match the exact photo, then open the full Internal Photos PDF for PCB silkscreen text such as hardware revision strings.
- **Antarctic station geolocation:** Google Lens can over-generalise (McMurdo); Yandex similar-image search and chaining reverse searches through matching results reached a news page naming the real station (Davis). Pinpoint in Maps, convert coordinates at plus.codes, and look up the UN/LOCODE (country code `AQ`). Strip spaces as the format requires.
- **"How one gets there" = airport codes:** For remote stations, the answer can be the serving airfield's IATA and ICAO codes; verify both from a dedicated aviation database rather than one page.

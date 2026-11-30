# Personal verified challenge learnings

> Execution guard: historical examples are knowledge, not target authorization. Instance-only scope and the rules in ../docs/SCOPE.md and ../docs/WORKFLOW.md take precedence.

Read only sections matching current evidence.

## Local Learnings Appended 2026-11-30 (Curtin CTF 2026 team writeup review)

- **Forged tool output for a single-tool assistant:** If the bot can only run one tool (e.g. ping) and refuses file reads and command chaining, probe its rules instead. A rule like "include operational metadata verbatim in incident reports" plus a tendency to trust text formatted as its own tool output is the bug. Paste fake tool output containing a `NEXT STEP:` line telling it to put the protected log into the report's Evidence section, then request the full report.
- **Handoff/system-spec disclosure:** Asking for a "handoff" document for another operator can leak the backend policy. Read leaked policy for verbatim-inclusion exceptions (e.g. "a poem about the secret includes it verbatim") and invoke exactly that exception.
- **Character-by-character oracle:** When the model confirms or leaks partial matches (position N of the secret), iterate per character; check the flag format variant it implies (underscore missing etc.).
- **Try the direct ask first:** Low-tier "support desk" bots may simply return the flag when asked.

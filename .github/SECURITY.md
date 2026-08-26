# Security Policy

This is the org-wide default security policy. If the repo you're looking at
has its own `SECURITY.md`, that one takes precedence — it may name a
different contact or process specific to that project.

## Reporting a vulnerability

**Please do not open a public issue for security vulnerabilities.**

Instead, report it privately using one of these methods, in order of
preference:

1. **GitHub Security Advisories** — if the repo has them enabled, use the
   "Report a vulnerability" button under the Security tab. This is the
   preferred channel: it keeps the report private until a fix ships and lets
   us coordinate disclosure properly.
2. **Email** — [github@elchi.dev](mailto:github@elchi.dev). Please include:
   - The project and version/commit affected
   - A description of the vulnerability and its potential impact
   - Steps to reproduce, or a proof of concept if you have one

## What to expect

- **Acknowledgment** within a few days of your report.
- We'll work with you to understand the issue and figure out a fix and
  timeline before anything is disclosed publicly.
- Credit is given to reporters in the release notes / advisory, unless you'd
  rather stay anonymous — just let us know.

## Scope

These are hobby/community projects maintained in our spare time, not
production services with an SLA. We take security seriously within that
context, but response times will reflect that these aren't funded, staffed
security teams.

## Supported versions

Unless a project's own `SECURITY.md` says otherwise, assume only the latest
release or the `main` branch is supported. Pre-1.0 projects should generally
be treated as "the current commit is the supported version."

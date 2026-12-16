# Security Policy

pi-shift-router runs inside your pi session and talks to the model providers you already
use. It has no server and adds no first-party telemetry. It does, on your behalf, read
provider credentials, send your message text to the judge model you configured, and keep
local cost and log records.

## Reporting a vulnerability

**Do not open a public issue.** Report it privately through GitHub's
[Report a vulnerability](https://github.com/green-dalii/pi-shift-router/security/advisories/new)
form.

Include what you did, what you observed, and the smallest reproduction you can manage. A
suggested fix is welcome but not required.

There is no SLA — this is a spare-time project. Expect a best-effort reply, and please
give me a reasonable window before public disclosure.

## Supported versions

The latest published 1.x release gets fixes. Older releases are best-effort: a fix
usually lands in the next release rather than as a backport.

## What is in scope

- The published npm package and the source in this repository.
- Anything that reads, stores, or sends data on a user's behalf: API keys, the message
  text sent to the judge, cost and usage records, and the router log file.
- The install and load path: `pi install`, the extension entry point, and the `dist/`
  build.

## What is not

- Vulnerabilities in pi-agent itself, in a model provider, or in a third-party package.
  Report those upstream.
- A tier or model choice you did not expect. That is a design question — open an issue.
- A bug that only reproduces after editing the source without rebuilding. Verify
  against a fresh `npm run build` first.

## How reports are handled

Reports are discussed in the private advisory thread. Please do not open a public issue
referencing the report until a fix or mitigation is available.

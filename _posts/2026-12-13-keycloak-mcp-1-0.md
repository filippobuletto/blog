---
title: "keycloak-mcp 1.0.0 is out, and 1.3.0 already"
excerpt: "I wrote about the road to 1.0.0 yesterday morning. By the evening the milestone was closed and the tag was pushed. Here is what shipped, what broke on purpose, and what 1.1.0 to 1.3.0 added in the next day."
permalink: /keycloak-mcp-1-0/
categories:
  - Programming
tags:
  - keycloak
  - mcp
  - java
  - quarkus
  - llm
header:
  overlay_image: /assets/images/keycloak-mcp-1-0-header.jpg
  overlay_filter: rgba(0, 0, 0, 0.5)
  caption: "Photo: [Simone Girlanda](https://www.flickr.com/photos/simonegirlanda/8146025453/), [CC BY-NC-ND 2.0](https://creativecommons.org/licenses/by-nc-nd/2.0/)"
  teaser: /assets/images/keycloak-mcp-1-0.png
  og_image: /assets/images/keycloak-mcp-1-0.png
toc: true
toc_sticky: true
---

Yesterday I published [the road to 1.0.0](/keycloak-mcp-road-to-1-0/) for
keycloak-mcp. It listed nine open issues and a list of things I wanted to
finish "before the tag". I didn't expect to need a new post this soon, but
the whole list went down in one Saturday, and three more releases followed
on Sunday.

![The keycloak-mcp logo, a stylized K in white and cyan, next to the project name and the line "An MCP server for the Keycloak Admin REST API"](/assets/images/keycloak-mcp-1-0.png)

The project has a logo now, the K above, and a social preview for the
repository. It arrived with 1.3.0. The server sends
it as its icon in the `initialize` result, as an SVG and a 64x64 PNG inside
`data:` URIs, so clients that show server icons need no network access to
load it. The Helm chart carries it too.

| Version | Date | Main change |
|---|---|---|
| 1.0.0 | 2026-12-12 | The milestone, and the first stable API |
| 1.1.0 | 2026-12-13 | Signed provenance and SBOMs |
| 1.2.0 | 2026-12-13 | Read-only mode |
| 1.3.0 | 2026-12-13 | Project icon, a page for other MCP clients |

The server now has 133 tools, up from 108 in the last post and 92 in the
first release.

## 1.0.0: the rest of the milestone

When I wrote the last post, #59 was in progress and #58 and #60 were still
open. They are done now.

**Client mappers and example tokens (#59).** You can add, update and delete
a client's protocol mappers, and add or remove its scope mappings.
`getExampleToken` asks Keycloak for the access token, ID token or userinfo
a user would get from a client. The "why is my `groups` claim missing"
question is now a loop: look at the token, change a mapper, look again.

**Groups and roles (#58).** Groups can be renamed, given attributes and
moved. Composite roles and client roles have their own tools, and both
groups and users can get roles mapped. The tools that can hand out admin
rights ask for confirmation, the same check 0.6.0 added for users.

**Keys, default groups and SMTP (#60).** `listRealmKeys` shows a realm's
keys without the key material. Default groups can be added and removed.
SMTP settings can be changed, cleared and tested, and `testSmtpSettings`
sends Keycloak's own test email. If you change the SMTP host, the tool asks
for the password again, because Keycloak drops the stored one in that case
and doesn't tell you.

## The review, and the breaking changes

#55 was the review I had planned to leave for last. I went through every
tool name and argument looking for the inconsistencies I described in the
last post, and found enough of them. Six changes went into 1.0.0 and the
changelog marks all of them **Breaking:**.

- `getRealmRole` was named for realm roles but also returned client roles, so
  it is now `getRole`.
- The client scope argument was `name` in some tools and `scope` in the
  mapper tools. It is `scope` everywhere. For a client role's owner, the
  argument is `roleClientId` instead of a second `clientId`.
- Client scope types are uppercase now, `DEFAULT` or `OPTIONAL`, like every
  other value list. The tool schemas list the allowed values.
- `deleteSession` takes `type` (`REGULAR` or `OFFLINE`) instead of an
  `offline` flag, like `listClientSessions`.
- Times in tool output are ISO-8601 UTC strings instead of epoch
  milliseconds, such as `2026-12-12T10:15:30.123Z`. `dateFrom` and `dateTo`
  still accept `yyyy-MM-dd` or epoch milliseconds.
- `getRealm` groups its settings like the realm tools do, as announced.

That is one batch of breaking changes in the last release before the tag,
as planned, so users migrate once. A client that works with 1.0.0 should
work with every 1.x.

The [versioning page](https://github.com/strengthened/keycloak-mcp/blob/main/docs/versioning.md)
says what counts as public surface and what is allowed to change in a minor
release. Descriptions, error messages and confirmation dialog text are free
to change. Tool names, arguments and output fields are not. It also says
which Keycloak the tests run against: 26.8.2. That is what is tested, not a
promise about other versions.

### A hole in the master guard

One fix went in just before the tag. Write tools
refuse the `master` realm, but the check compared the realm name as typed.
On MySQL and MariaDB, with their default collations, `MASTER` or `master `
with a trailing space reaches the same realm. So the guard now refuses the
name in any case and with surrounding spaces.

## 1.1.0: proof of where the build came from

A server that can delete a realm should come with a way to check what you
are running. Every release asset and image now carries a signed build
provenance attestation, and each image and binary has a CycloneDX SBOM.
Checking one takes a single command:

```bash
gh attestation verify oci://ghcr.io/strengthened/keycloak-mcp:1.3.0-native \
  --repo strengthened/keycloak-mcp
```

The native image keeps its SBOM at `/work/application.cdx.json`, so scanners
like Trivy see the Java libraries compiled into the binary and not just the
distroless base.

Most of this release was CI work, and the release job needed a few fixes on the way.
Maven Central rate limited the wrapper's distribution download, so the
workflow now retries it, and the wrapper checks the distribution's SHA-256.
The chart workflow had to log in to GHCR with Docker credentials before it
could attest.

## 1.2.0: read-only mode

Some people only want the server to look at a realm. Read-only mode does
that with one variable:

```bash
MCP_READ_ONLY=true
```

With it, the server lists and runs only the tools whose `readOnlyHint` is
true, over stdio and over HTTP. The write tools are gone from the list, so a
call to one fails as an unknown tool. The `setup-client` prompt is hidden
too, because it only creates things. In the chart it is the `readOnly`
value.

It keeps write tools out of the model's reach. It is not a permission, so
the Keycloak identity behind the server should still only have roles like
`view-realm`, `view-users` and `view-clients`. I'd start there for any first
try on a real realm.

## 1.3.0: other clients

Until now I tested with Claude Code, and the docs showed it. 1.3.0 adds a
[page for other clients](https://github.com/strengthened/keycloak-mcp/blob/main/docs/clients.md):
Codex, Gemini CLI, opencode, pi, VS Code with GitHub Copilot, Copilot CLI,
Cursor, Cline and Goose, each with the stdio, shared HTTP and browserless
setup. I only check the Claude Code section myself. The others follow each
client's own docs, and the page says so.

Desktop clients sign in on a loopback callback with their own port, and the
issuer realm's public client had one fixed redirect URI. It now registers
`http://localhost/*` and `http://127.0.0.1/*`. A realm set up with the old
URI keeps working for Claude Code, but for any other client you need to add
those two URIs to the `keycloak-mcp` client.

## What's next

The surface is frozen, so new work is additive: organizations and the other
large areas from the #24 tracking issue go to 1.x. If a client of yours
breaks on a tool name or an output field, that is a bug in the contract and
I'd like to hear about it in an
[issue](https://github.com/strengthened/keycloak-mcp/issues).

To try it, read the
[risks page](https://github.com/strengthened/keycloak-mcp/blob/main/docs/risks.md),
turn on `MCP_READ_ONLY`, and point it at a test Keycloak.

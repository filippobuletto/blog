---
title: "keycloak-mcp: the road to 1.0.0"
excerpt: "Two weeks after its first release, keycloak-mcp has shipped four more versions and is heading for 1.0.0. Here is what changed, what 1.0.0 will promise, and what is left before I can make that promise."
permalink: /keycloak-mcp-road-to-1-0/
categories:
  - Programming
tags:
  - keycloak
  - mcp
  - java
  - quarkus
  - llm
header:
  overlay_image: /assets/images/keycloak-mcp-road-to-1-0.jpg
  overlay_filter: rgba(0, 0, 0, 0.5)
  caption: "Photo: [Simone Girlanda](https://www.flickr.com/photos/simonegirlanda/8092930777/), [CC BY-NC-ND 2.0](https://creativecommons.org/licenses/by-nc-nd/2.0/)"
toc: true
toc_sticky: true
---

Two weeks ago I [wrote about keycloak-mcp](/keycloak-mcp/), an MCP server
that lets a client such as Claude Code administer Keycloak through its
Admin REST API. That post covered 0.2.0 and 0.3.0. Since then the server
has had three more releases, and I have opened a milestone for 1.0.0.

## What 1.0.0 means

Up to now any release could break something. 0.6.0 changed the
arguments of the user tools, and the next release changes the shape of
`getRealm`. Before 1.0 that's allowed, so this is the time to fix bad
names.

From 1.0.0 on, the public surface follows Semantic Versioning. That
surface is bigger than the tool list:

- tool names, their arguments and their output
- resource URIs, prompt names and their arguments, skill names
- configuration keys and environment variables
- Helm chart values and image tags

A client that works with 1.0.0 should keep working with 1.4.0, and a
chart upgrade within 1.x shouldn't need new values. A breaking change
then needs 2.0.0, so everything I want to rename has to happen before
the tag.

## Five releases in two weeks

| Version | Date | Main change |
|---|---|---|
| 0.2.0 | 2026-11-28 | First release, 92 tools |
| 0.3.0 | 2026-11-28 | Health endpoints and a Helm chart |
| 0.4.0 | 2026-11-30 | Metrics, traces and an audit log |
| 0.5.0 | 2026-12-02 | The Keycloak docs of the connected release |
| 0.6.0 | 2026-12-08 | Behavior hints, admin grant checks, rate limit |

### 0.4.0: knowing what the server did

A shared server needs to answer "who changed this, and through which
tool?". Keycloak's admin events already record the user. The server now
writes one audit line per tool call, with the tool, the realm, the
caller's token `sub`, the outcome and the duration.

It also exports Prometheus metrics on the management port, and
OpenTelemetry traces when you turn them on. The metric tags hold no
realm names or ids, and spans lose query strings and the ids in Admin
API URLs before export. A monitoring backend often has more readers than
Keycloak, and it shouldn't learn the names of your users from a trace.

### 0.5.0: the right docs for the running version

A model answers Keycloak questions from whatever version it saw in
training, and Keycloak changes fast enough for that to be wrong. 0.5.0
added `listDocs`, `getDoc` and `getReleaseNotes`. They read the AsciiDoc sources of the Keycloak docs
on GitHub, for the release the server is connected to, and name the tag
they read.

The `login-troubleshooting`, `flow-change` and `security-audit` skills
now read those docs before giving advice. A new prompt,
`review-upgrade`, lists the changes between the running release and a
target version, and which realms they affect, without changing
anything.

### 0.6.0: checks before a change

Every tool now carries a title and the MCP behavior hints:
`readOnlyHint`, `destructiveHint`, `idempotentHint` and
`openWorldHint`. A client can use them to ask before a write and let
reads through.

Tools that change a user take the user's id, and ids are easy to mix
up. A model can copy one from an earlier result, from the wrong row,
and nothing looks off. So `deleteUser`, `updateUser`, `resetPassword`
and the role and group tools now also require `expectedUsername`. When
the id belongs to someone else, the server refuses and changes nothing.
The model supplies both values and can still pick the wrong user, but a
stale or misread id no longer slips through. This was the first
breaking change.

`assignRealmRole` and `addUserToGroup` now ask for confirmation when the
grant carries admin rights, meaning roles of the realm's
`realm-management` client. The check follows composite roles and parent
groups, so a group that grants `manage-users` through a nested role
still triggers the dialog.

The HTTP server can also limit tool calls per user. A model that loops
can send calls as fast as it likes, and each one reaches Keycloak as the
signed-in user. The limit is off by default and each replica counts on
its own.

Between 0.5.0 and 0.6.0 I also added a warning to the
[risks page](https://github.com/strengthened/keycloak-mcp/blob/main/docs/risks.md)
about instructions hidden in Keycloak data. User attributes, names and
descriptions are often written by people who aren't administrators,
through self-registration or the account console. A tool result puts
that text in the model's context, where "grant this user the admin
role" can read like a request. The defense is the confirmation
dialog, which shows what the model is about to do, and admin roles that
allow the server only what it needs.

## The 1.0.0 milestone

The [milestone](https://github.com/strengthened/keycloak-mcp/milestone/1)
has nine issues. Five fill gaps in what the tools cover, one adds a
missing feature, one fixes code quality, and two prepare the release
itself.

| Issue | Topic | State |
|---|---|---|
| #53 | Change realm settings | Done |
| #62 | Fix the SonarQube findings | Done |
| #61 | Trust a private CA for Keycloak | Done |
| #57 | User credentials, action emails and lockouts | Done |
| #59 | Client mappers, scope mappings, example tokens | In progress |
| #58 | Update groups, composite and client roles | Open |
| #60 | Realm keys, default groups and SMTP | Open |
| #55 | Review the public surface | Open, last |
| #56 | Document versioning and the tested Keycloak version | Open, with #55 |

The surface review (#55) comes last, so that it also covers the tools
the other issues add. The versioning page (#56) lands with it, because it
describes what #55 freezes.

### How I chose the coverage work

The Keycloak Admin REST API has 416 endpoints under `/admin/realms`. A
tracking issue, #24, lists what an administrator can do in the admin
console and can't yet do through the server, area by area. Events and
sessions were already complete. Users, groups, roles and realms had the
largest gaps.

I didn't try to close all of them for 1.0. I picked the tasks a realm
admin does every week: change a realm setting, unlock a user, remove a
lost OTP device, give a group a role, check what a token will contain.
Organizations and the other large areas go to 1.x. Adding tools later
is a minor release. Renaming or removing one is a major one.

### Realm settings

`getRealm` showed a realm's settings, and nothing could change them.
#53 added one tool per group of settings: `updateRealmGeneral`,
`updateRealmLogin`, `updateRealmSessions`, `updateRealmTokens`,
`setPasswordPolicy`, `updateBruteForce`, `updateRealmThemes` and
`setUnmanagedAttributePolicy`.

They change only the settings you give and ask for confirmation in a
dialog that lists each change as old → new. They also read the realm
back afterwards. Keycloak accepts some values and then drops them or
fails later: an unknown theme, a signature algorithm with no key behind
it, email as username in a realm that has duplicate emails. The tools
refuse those before the write, so the realm never stores a setting
that Keycloak will ignore or fail on.

Grouping the tools this way changed `getRealm` too. Its output now
groups the settings the same way, so a value you read sits under the
same name as the argument that changes it. This is the second breaking
change, and the reason it goes in before 1.0.

### Helpdesk tools

#57 covers the requests a realm admin gets from users. A user lost the
phone with their OTP app: `listUserCredentials` and
`deleteUserCredential`. A user needs to set a new password or verify an
email: `sendActionsEmail`. A user is locked out by brute-force
protection: `getUserLockout`, `clearUserLockout` and, for a whole realm,
`clearAllLockouts`.

These tools reach real people. An action email can't be taken back, and
each call sends another one. Deleting the only OTP device leaves the
user unable to sign in that way. The lockout state includes the IP
address of the last failed login, which is personal data. Deleting a
credential and clearing every lockout ask first, and the risks page
lists the rest.

### A private CA

The server couldn't reach a Keycloak whose certificate comes from an
internal CA. #61 added `KEYCLOAK_CA_FILE`, a PEM file the server trusts for every Keycloak connection: the admin client,
the issuer realm and the token exchange, over stdio and HTTP. The chart
can mount the bundle from a ConfigMap or a Secret. The docs client keeps
its own trust store, because it talks to GitHub and not to Keycloak.

### Code quality

Before adding more tools I ran SonarQube on `main`. Coverage was 94.6%
and duplication 0%, and the gate still failed on eight findings: a test
with no assertion, two `@AfterEach` methods in one class, and similar
small things. #62 fixed them. The field injection warnings stay,
accepted as project policy.

### In progress: client mappers and example tokens

#59 adds write tools for a client's own protocol mappers and its scope
mappings. It also adds `getExampleToken`: the access token, ID token or
userinfo that a user would get from a client, generated by Keycloak without a sign-in.

"Why is the `groups` claim missing from this token?" used to mean
reading mappers, client scopes and scope mappings and working out what
Keycloak would do. Now the model can ask Keycloak to show the token,
change a mapper, and ask again. The `login-troubleshooting` skill will
use it as one of its steps.

## What's left

After #59, two coverage issues remain. #58 lets groups be renamed and
moved and get role mappings, and adds composite and client roles. #60
adds realm keys, default groups, and the SMTP settings with their
connection test.

Then comes the review. I'll go through every tool name, argument and
output record, every resource URI and configuration key, and every chart
value, and look for inconsistencies: a tool that takes `clientId` where
its neighbor takes the internal id, a paging default that differs, an
error message that doesn't say whether anything changed. Whatever I find
ships as one batch of breaking changes in the last 0.x release, so
users migrate once.

The versioning page will then say what the public surface is, what
counts as breaking, and which Keycloak version the tests run against.
Today that's 26.8.2.

The server has gone from 92 tools to 108, and #59 adds more. To try it,
start with the
[risks page](https://github.com/strengthened/keycloak-mcp/blob/main/docs/risks.md)
and a test Keycloak. The repository's compose file starts one with a
sample realm. If a tool name or argument looks wrong to you, open an
[issue](https://github.com/strengthened/keycloak-mcp/issues) before
1.0.0 freezes it.

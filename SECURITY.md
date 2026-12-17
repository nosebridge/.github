# Security policy

## Reporting a vulnerability

Please don't report security problems in public issues, discussions or pull requests.

Report them privately on GitHub: in the affected repository, go to the **Security** tab and choose
**Report a vulnerability**. If you don't know which repository is affected, report it in
[nosebridge/nosebridge](https://github.com/nosebridge/nosebridge/security/advisories/new).

Include:

- what's affected (repository, package and version, platform)
- how to reproduce it
- what impact you expect

We aim to reply within 3 working days, and to agree on a fix and disclosure timeline with you
within 10. Once a fix is released we publish a GitHub security advisory. We credit you in it,
unless you'd rather stay anonymous.

## Supported versions

Fixes go into the latest release of each `@nosebridge/*` package. Nosebridge is at 0.x, so please
update to the latest version before reporting.

## Scope

In scope:

- every repository in the [nosebridge](https://github.com/nosebridge) organization
- the `@nosebridge/*` packages on npm
- the websites [nosebridge.dev](https://nosebridge.dev) and
  [docs.nosebridge.dev](https://docs.nosebridge.dev)

Out of scope (report these to their owners):

- Meta's Wearables Device Access Toolkit, the Meta AI app and the glasses: Meta's
  [bug bounty program](https://bugbounty.meta.com/)
- Expo and React Native: their own security policies

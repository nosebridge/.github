# Contributing to Nosebridge

Thank you for helping. Bug reports, fixes, docs and examples are all welcome.

This guide applies to every repository in the [nosebridge](https://github.com/nosebridge)
organization. A repository with its own `CONTRIBUTING.md` has its own setup steps and
conventions. Follow those first. The SDK's guide is in
[nosebridge/nosebridge](https://github.com/nosebridge/nosebridge/blob/main/CONTRIBUTING.md).

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). If you find a security
problem, don't open an issue. Follow [SECURITY.md](SECURITY.md) instead.

## Before you start

- **Bugs and features:** for anything bigger than a small fix, open an issue in the repository
  first, so we can agree on the approach before you write it.
- **Questions:** ask in [Discussions](https://github.com/nosebridge/nosebridge/discussions).
- **Problems in Meta's toolkit itself** (not in Nosebridge) belong in Meta's repositories:
  [meta-wearables-dat-ios](https://github.com/meta/meta-wearables-dat-ios) and
  [meta-wearables-dat-android](https://github.com/meta/meta-wearables-dat-android).

## Making a change

1. Fork the repository and branch from `main`.
2. Make the change. Add tests where it makes sense.
3. Run the repository's checks before you push. Its README or `package.json` scripts list them.
4. If you change something users can see, update the docs and examples in the same pull request.
5. Open a pull request and fill in the template.

### Pull requests

- Write the title as a [Conventional Commit](https://www.conventionalcommits.org), for example
  `fix(camera): stop the stream when the session ends`. Pull requests are squash-merged, so the
  title becomes the commit on `main`.
- Keep one change per pull request. Small pull requests get reviewed sooner.
- In repositories that use [Changesets](https://github.com/changesets/changesets), add a changeset
  (`pnpm changeset`) for any change a package user would notice.
- Say what you tested on: simulator, emulator, phone, glasses, browser.

### Meta's toolkit

Never commit Meta's binaries, SDK files or reference docs. Nosebridge downloads them at build time,
and they are covered by Meta's terms.

## License

Contributions are licensed under the repository's license. Unless a repository says otherwise,
that is the [MIT License](LICENSE).

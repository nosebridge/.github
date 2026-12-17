# Getting help

- **Documentation:** [docs.nosebridge.dev](https://docs.nosebridge.dev) covers setup, every
  package and the error codes.
- **Examples:** the [example app](https://github.com/nosebridge/nosebridge/tree/main/apps/example)
  uses every package, with code that's written to be read.
- **Questions and ideas:** [GitHub Discussions](https://github.com/nosebridge/nosebridge/discussions).
- **Bugs:** open an issue in the repository the bug is in. Include the versions, the platform and
  steps to reproduce it.
- **Security problems:** see [SECURITY.md](SECURITY.md). Never open a public issue.

Many problems come from setup rather than code. Before you ask, check that:

- you're using a development build, not Expo Go
- the glasses are paired in the Meta AI app with Developer Mode on (or try
  `@nosebridge/mock-device`)
- you ran `npx expo prebuild --clean` after adding or updating a `@nosebridge/*` package

Problems in Meta's toolkit itself belong in Meta's repositories
([iOS](https://github.com/meta/meta-wearables-dat-ios),
[Android](https://github.com/meta/meta-wearables-dat-android)).

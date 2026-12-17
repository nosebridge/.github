<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
    <img src="logo-light.svg" alt="Nosebridge logo" width="72" height="72">
  </picture>
</p>

<h1 align="center">Nosebridge</h1>

<p align="center">
  <b>Build apps for Meta's AI glasses in TypeScript.</b><br>
  An SDK, tools and services for Ray-Ban Meta and Meta Ray-Ban Display glasses.
</p>

<p align="center">
  <a href="https://nosebridge.dev">Website</a> ·
  <a href="https://docs.nosebridge.dev">Docs</a> ·
  <a href="https://www.npmjs.com/org/nosebridge">npm</a> ·
  <a href="https://github.com/nosebridge/nosebridge">Source</a>
</p>

## Available now: glasses in your Expo app

Nosebridge bridges Meta's [Wearables Device Access Toolkit](https://wearables.developer.meta.com/docs/develop/)
to Expo and React Native. Your phone app connects to the glasses, streams their camera, takes
photos and draws UI on the Display glasses. It uses one TypeScript API for iOS and Android. You
don't need glasses to start: simulated glasses run in the iOS Simulator and the Android emulator.

```sh
npx expo install @nosebridge/core @nosebridge/camera
```

| Package                   | What it does                                                                    |
| ------------------------- | ------------------------------------------------------------------------------- |
| `@nosebridge/core`        | Setup, registration with the Meta AI app, permissions, devices and sessions     |
| `@nosebridge/camera`      | Camera streaming, native preview, photos, recording and frame processors        |
| `@nosebridge/display`     | Layouts, images, video and taps on Meta Ray-Ban Display glasses, written in JSX |
| `@nosebridge/mock-device` | Simulated glasses for development and tests                                     |
| `@nosebridge/inputs`      | Experimental: touchpad, buttons and Neural Band gestures                        |
| `@nosebridge/motion`      | Experimental: motion sensors and head orientation                               |
| `@nosebridge/speech`      | Experimental: speech recognition on the glasses                                 |

Start with the [quick start](https://github.com/nosebridge/nosebridge#quick-start), or read the
[example app](https://github.com/nosebridge/nosebridge/tree/main/apps/example). It uses every
package.

## What's next: one platform for Meta glasses apps

Expo gives React Native one set of tools. Nosebridge aims to do the same for Meta glasses. There
will be two ways to build:

- **Phone apps:** Expo and React Native, talking to the glasses through Meta's toolkit (the
  packages above).
- **Glasses web apps:** HTML, CSS and JavaScript that run on the Meta Ray-Ban Display glasses,
  built on Meta's Wearables UI Toolkit.

Both will share these tools and services:

| Planned                     | What it does                                                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `npx create-nosebridge-app` | Starts a project from a template: a phone app, a glasses web app, or both                                          |
| `nosebridge` CLI            | Installs compatible versions, runs a dev server with a glasses preview, checks your setup, deploys                 |
| SDK releases                | Package versions tested together, with a table of the toolkit, glasses software, Meta AI app and Expo versions they support |
| Glasses UI kit              | Themes for Meta's UI Toolkit, ready-made screens, a Figma kit and accessibility checks                             |
| Phone sign-in               | Users sign in to Google, Slack or Microsoft on their phone instead of typing on the glasses                        |
| Develop without glasses     | Simulated glasses for phone apps and a 600×600 screen preview for web apps                                         |
| Hosted services             | Deploys a glasses web app with one command. An AI proxy keeps your OpenAI or Anthropic keys off the device         |
| Playground and examples     | Edit a glasses web app in the browser, browse example apps and see what others have built                          |

These plans may change. Releases and changelogs are on
[GitHub](https://github.com/nosebridge/nosebridge/releases).

## Get involved

- Questions and ideas: [Discussions](https://github.com/nosebridge/nosebridge/discussions)
- Bugs: [open an issue](https://github.com/nosebridge/nosebridge/issues/new/choose)
- [Contributing](https://github.com/nosebridge/.github/blob/main/CONTRIBUTING.md) ·
  [Code of Conduct](https://github.com/nosebridge/.github/blob/main/CODE_OF_CONDUCT.md) ·
  [Security](https://github.com/nosebridge/.github/blob/main/SECURITY.md) ·
  [Support](https://github.com/nosebridge/.github/blob/main/SUPPORT.md)

<sub>Nosebridge is a community project, released under the MIT License. It is not affiliated with
or endorsed by Meta. Using Meta's toolkit means agreeing to the
[Meta Wearables Developer Terms](https://wearables.developer.meta.com/terms).</sub>

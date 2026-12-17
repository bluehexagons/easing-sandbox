# Easing Lab

[![Test and deploy Pages](https://github.com/bluehexagons/easing-sandbox/actions/workflows/pages.yml/badge.svg)](https://github.com/bluehexagons/easing-sandbox/actions/workflows/pages.yml)

A TypeScript browser interface for [`@bluehexagons/easing`](https://github.com/bluehexagons/easing), including its named curves, constructors, and composition utilities.

**[Open Easing Lab](https://bluehexagons.github.io/easing-sandbox/)**

## Features

- All 33 parameter-free curves from `@bluehexagons/easing/named`
- Synchronized multi-curve playback and opt-in viewport autoplay that follows previews as you scroll
- Loop, rewind, same-easing alternate, once, and custom timeline repeat styles
- Custom timeline recipes for an active curve or composition, sine wobble, rigid steps, and bouncing return motion
- A shared duration range from 300 milliseconds to 30 seconds
- Switchable curve, movement, scale, rotation, and color visualizations across presets, recipes, and composition tools
- A persistent active-curve player with mobile preview plus compact and expanded modes
- Live scrubbing, curve plotting, output values, copyable TypeScript, and an editable function sandbox
- A live advanced-constructor workbench with presets, randomized inputs, and draggable points for springs, elastic responses, Béziers, Hermite curves, piecewise paths, splines, steps, blends, pipelines, and split curves
- Composition helpers including `compose`, `mix`, `clamp`, `reverse`, `repeat`, `alternate`, and `invert`, with one-click application to the active curve
- Copyable TypeScript examples for every selection
- Search, curve-family filters, responsive layouts, and reduced-motion support

## Development

Use Node.js 24 (`.nvmrc`) and the committed npm lockfile.

```sh
npm ci
npm run dev
```

Basaltwater on Debian is the reference development environment, following the
[shared project standards](https://github.com/bluehexagons/basaltwater/blob/main/docs/agents/project-standards.md).
Use `nvm use` on an ordinary Node installation, or
`basaltw node exec -- npm run check` to select the same project major on
Basaltwater without changing the host default. No Basaltwater services are
required to build or check the app on Linux or Windows 11.

To make the development server reachable from other devices on your local
network, use:

```sh
npm run host
```

This changes Vite's bind address; the VM firewall or an infrastructure gateway
must still permit access to the printed port.

Run all local checks and create the production bundle with:

```sh
npm run check
```

The latest Easing release is ahead of the npm registry. This project pins the
GitHub release archive and verifies its integrity through the npm lockfile.

## Deployment

[`.github/workflows/pages.yml`](.github/workflows/pages.yml) checks `main` after
pushes and manual runs started by maintainers on `main`. It uploads the Vite
production build and deploys the public site through GitHub Pages using actions
pinned by commit SHA.

Keep pull request checks local with `npm run check`. In the repository's
**Settings → Actions → General**, keep **Require approval for all external
contributors** enabled so workflows proposed in fork pull requests require
maintainer approval. Keep workflow triggers limited to maintainer-controlled
events.

The public deployment is available at
[bluehexagons.github.io/easing-sandbox](https://bluehexagons.github.io/easing-sandbox/).
GitHub Pages is configured to use **GitHub Actions** as its source. Vite uses
relative asset paths, so the production bundle works at the repository path
(`/easing-sandbox/`) without environment-specific configuration.

<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="not-tuition — Project Banner" />
</p>

# not-tuition — Gatsby & Firebase Web App

## Detailed Summary

Static/PWA web application built with **Gatsby**, **React**, and **Firebase** hosting config (`firebase.json`, `.firebaserc`), featuring countdown and particle UI components (`react-countdown`, `react-particles-js`), offline/manifest plugins, and Jest tests.

## Architecture / Flow Diagram

```mermaid
flowchart LR
  SRC["Gatsby Pages & Components (src/)"] --> BUILD["Gatsby Build + Offline/Manifest Plugins"]
  BUILD --> PUB["public/ Static Bundle"]
  PUB --> FB["Firebase Hosting / gh-pages"]
```

## Process Flow

```mermaid
flowchart LR
  A["1. npm run develop for local dev"] --> B["2. Run Jest tests in tests/"]
  B --> C["3. Build static bundle & deploy via Firebase or gh-pages"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Gatsby, React, JavaScript, CSS |
| **Plugins** | `gatsby-plugin-offline`, `gatsby-plugin-manifest`, `react-helmet` |
| **UI Extras** | `react-countdown`, `react-particles-js` |
| **Hosting & Tests** | Firebase Hosting, `gh-pages`, Jest, Prettier |

## Getting Started

```bash
npm install
npm run develop
```

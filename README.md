# 🕊️ ARA 5334 · Curator · Stress Management

[![CI](https://github.com/allyxzs/ara5334/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5334/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5334/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5334/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5334/)

## About
A local-first, trilingual mind agent for **Stress Management** in the **Curator** role. Explore traditions, etiquette and budget ideas.

- 🕊️ Stress Management goals
- 🕊️ Stress Management kit
- 🕊️ Stress Management calendar
- 🕊️ Stress Management favorites

## Screenshot
![ARA 5334 screenshot](docs/screenshot.png)

## Demo
![ARA 5334 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Educational well-being content only: it does not diagnose and does not replace therapy or professional care. If you are in crisis, seek professional or emergency help.

## Development
Crystal is the primary language: the tested core lives in `src/ara5334.cr` with specs in `spec/ara5334_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```

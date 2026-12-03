<h1 align="center">Sturdy Telegram — Interactive Loading Screen</h1>

<p align="center">A standalone, themeable loading-screen UI experiment built with vanilla HTML, CSS and JavaScript.</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square" />
  <img alt="CSS" src="https://img.shields.io/badge/CSS-1572B6?style=flat-square" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-B59B00?style=flat-square" />
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-64748b?style=flat-square" /></a>
</p>

## Overview

Sturdy Telegram is a frontend UI concept for an application startup screen. It presents a simulated multi-stage loading experience with progress indicators, task states and a welcome view.

## Features

- Animated linear and circular progress indicators
- Simulated loading phases, task lists and estimated remaining time
- Light and dark themes with a saved preference
- Theme initialization based on the system color scheme
- An Enter button enabled when the loading sequence finishes
- Single-file implementation without a build step

## Run locally

```bash
git clone https://github.com/Mgbaskan/sturdy-telegram.git
cd sturdy-telegram
```

Open [index.html](index.html) in a modern browser, or serve the directory with a local static web server.

## Project structure

| Path | Purpose |
| --- | --- |
| [index.html](index.html) | UI markup, styling and loading simulation |
| [LICENSE](LICENSE) | Apache 2.0 license |

## Current scope

The loading phases are a UI simulation, not live backend initialization or resource-loading telemetry. The repository is an independent interface experiment and is not a Telegram client or integration.

## License

See [LICENSE](LICENSE) for the Apache 2.0 license.

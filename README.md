# Insightwell

**Ask your data anything, by typing or by voice, and get charts and plain-English answers you can trust.**

Insightwell is a local AI analytics workspace that runs on your own computer.
- You ask a question, such as "Which city had the worst air last winter?"
- A team of six AI analysts plans the analysis, and a database engine computes every number.
- The answer comes back as two to four charts chosen for the data, a short written answer, and the reasoning behind it.
- You can restyle any chart, build your own, pin charts to boards, and compare places or periods side by side.

Version 2 adds a landing page with a live demo, private accounts, a chart studio, boards, a compare page, analytics on any uploaded dataset, dark and light theme pairs, a custom icon set, and much more motion and 3D.

![Tour preview](video/preview.gif)

▶ **Full 83-second tour:** [video/insightwell-tour.mp4](video/insightwell-tour.mp4)

> This repository is a showcase: screenshots and a demo video only. The source code is private.

![Landing page](screenshots/showcase-landing-hero--saffron-dusk.png)

## Highlights

| | |
|---|---|
| **Landing page and live demo** | Explains the app with a working ask demo. "Try the live demo" opens a guest workspace with sample data, no sign-up needed |
| **Private accounts** | Each person sees only their own answers, uploads, boards and watches, read through their own private database connection. The first account is the owner and manages the AI keys |
| **2 to 4 charts per answer** | Chosen by the data and never padded. A single-number question gets one |
| **Chart studio** | Change colours (10 palettes), switch chart type, add a chart, or build one from any columns. A built-in advisor suggests a better chart only when it is clearly better |
| **Boards** | Pin figures and notes, resize and reorder tiles, refresh them on new data, and present a board full screen |
| **Compare** | Two cities, periods or groups side by side, with the difference explained in plain words |
| **Any dataset** | Radar, forecast, what-if, story, map, watches and insight of the day all work on your own Excel or CSV uploads, driven by their columns |
| **Six-agent AI team** | Planner, Analyst, Statistician, Skeptic, Judge and Narrator, running on Gemini with automatic rotation across keys and models |
| **Numbers you can trust** | Every figure is computed by DuckDB, and any number the AI writes is checked against the computed facts before it is shown |
| **Works offline too** | Saved expert answers and a built-in analyst take over when no AI key is available. A status dot shows green, amber or grey |
| **Anomaly radar** | Finds unusual days automatically, such as the Diwali smog spikes, against a seasonal baseline |
| **Live 3D map** | One tower per city: height is fine dust, colour is the air quality band, and farm fires glow. Drag to turn it |
| **Forecast and what-if** | Benchmarks several forecasting methods and uses the most accurate, with sliders for "what if wind were 20% stronger?" |
| **Story mode, watches, voice** | Animated slide decks that read themselves aloud, hourly alerts, and "Hey Jarvis" to ask hands-free |
| **Theme pairs** | Pick a dark theme and a light theme separately; T switches between them, or follow your computer's setting |

The flagship dataset is **India air quality**: 24 cities, daily from 2024 to 2026, plus farm-fire points. It is shown here as modelled practice data built on real seasonal patterns.

## Screens

| | |
|---|---|
| ![Home](screenshots/showcase-home--saffron-dusk.png) | ![Answer with figure menu](screenshots/showcase-answer-figure-menu--saffron-dusk.png) |
| **Home:** ask, insight of the day, recent answers | **Answer:** a figure's colour menu open |
| ![Chart studio](screenshots/showcase-studio-suggestion--saffron-dusk.png) | ![Board](screenshots/showcase-board--saffron-dusk.png) |
| **Chart studio** with the advisor's suggestion | **A board** of pinned charts and a note |
| ![Compare](screenshots/showcase-compare--saffron-dusk.png) | ![Radar](screenshots/showcase-radar-diwali--saffron-dusk.png) |
| **Compare** two cities | **Anomaly radar** finding the Diwali spikes |
| ![3D map](screenshots/showcase-map-3d--saffron-dusk.png) | ![Theme pair](screenshots/showcase-appearance-theme-pair--saffron-dusk.png) |
| **Live 3D map** | **Appearance:** choosing a dark and light pair |
| ![Answer, light](screenshots/answer--monsoon.png) | ![Board, light](screenshots/board--monsoon.png) |
| **Answer** in Monsoon (light) | **Board** in Monsoon |
| ![Upload](screenshots/data-upload--monsoon.png) | ![Forecast](screenshots/forecast--saffron-dusk.png) |
| **Your own data** with its health check | **Forecast and what-if** |
| ![Story](screenshots/story-air--saffron-dusk.png) | ![Watches](screenshots/watch--saffron-dusk.png) |
| **Story mode** | **Watches and alerts** |
| ![Sign in](screenshots/signin--saffron-dusk.png) | ![Account](screenshots/account--monsoon.png) |
| **Sign in** | **Account** |
| ![Landing, light](screenshots/welcome--monsoon.png) | ![Under the hood](screenshots/under-the-hood--monsoon.png) |
| **Landing** in Monsoon | **Under the hood:** every query and model call |

<p align="center"><img src="screenshots/showcase-landing-phone--saffron-dusk.png" width="300" alt="Landing page on a phone"></p>
<p align="center"><b>The landing page on a phone</b></p>

All 24 screenshots are in [screenshots/](screenshots/).

## Built with

React 19, TypeScript, Vite, Tailwind, ECharts and echarts-gl, three.js, framer-motion · FastAPI, DuckDB, pandas, statsmodels, scikit-learn · Google Gemini · openWakeWord

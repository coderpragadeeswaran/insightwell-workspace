# Insightwell

**Ask your data anything, by typing or by voice, and get charts and plain-English answers you can trust.**

Insightwell is a local AI analytics workspace.
- You ask a question, such as "Which city had the worst air last winter?"
- A team of six AI analysts plans the analysis.
- A database engine computes every number.
- The answer comes back as one to three charts, a short written answer, and the reasoning behind it.

Say "Hey Jarvis" to ask without touching the keyboard, then change the charts by talking: "make it a pie chart", "only Delhi", "undo".

![Tour preview](video/preview.gif)

▶ **Full 70-second tour:** [video/insightwell-tour.mp4](video/insightwell-tour.mp4)

> This repository is a showcase: screenshots and a demo video only. The source code is private.

## Highlights

| | |
|---|---|
| **Six-agent AI team** | Planner, Analyst, Statistician, Skeptic, Judge and Narrator, running on Gemini with automatic rotation across keys and models |
| **Numbers you can trust** | Every figure is computed by DuckDB, and any number the AI writes is checked against the computed facts before it is shown |
| **Works offline too** | Saved expert answers and a built-in analyst take over when no AI key is available. A status dot shows green, amber or grey |
| **Living canvas** | Edit charts by voice or text, with undo, redo and version history. Click any point to ask about it |
| **Why engine** | Explains what drove a change, segment by segment |
| **Forecast and what-if** | Benchmarks several forecasting methods and shows the most accurate, with sliders for "what if wind were 20% stronger?" |
| **Health translator** | Turns PM2.5 into India's air quality index and who is at risk |
| **Live 3D map** | One tower per city: height is fine dust, colour is the air quality band, and farm fires glow. Play through the months |
| **Anomaly radar** | Finds unusual days automatically |
| **Story mode** | Turns any dataset or answer into an animated slide deck that can read itself aloud |
| **Watches** | Rules like "tell me when Delhi AQI goes above 300", checked every hour |
| **Your own data** | Excel or CSV upload, with a health check that fixes small problems and explains the rest |
| **Six themes** | Three dark and three light, with an editorial "almanac" look: serif headlines, numbered figures, marginal notes |

The flagship dataset is **India air quality**: 24 cities, daily from 2024 to 2026, plus farm-fire points. Shown here as modelled practice data built on real seasonal patterns.

## Screens

Saffron dusk (dark) and Monsoon (light), the two main themes.

| | |
|---|---|
| ![Home](screenshots/home--saffron-dusk.png) | ![Home, light](screenshots/home--monsoon.png) |
| **Home:** ask, insight of the day, recent answers | |
| ![Answer](screenshots/answer--saffron-dusk.png) | ![Answer, light](screenshots/answer--monsoon.png) |
| **Answer:** headline, figures, findings, health advice, the AI team's working | |
| ![Map](screenshots/map--saffron-dusk.png) | ![Forecast](screenshots/forecast--saffron-dusk.png) |
| **Live 3D map** | **Forecast and what-if** |
| ![Radar](screenshots/radar--saffron-dusk.png) | ![Story](screenshots/story--saffron-dusk.png) |
| **Anomaly radar** | **Story mode** |
| ![Data](screenshots/data-air--monsoon.png) | ![Settings](screenshots/settings--monsoon.png) |
| **Dataset and health check** | **Settings and AI keys** |
| ![Watches](screenshots/watch--monsoon.png) | ![Under the hood](screenshots/under-the-hood--monsoon.png) |
| **Watches and alerts** | **Under the hood:** every query and model call |

All 24 screenshots are in [screenshots/](screenshots/).

## Built with

React, TypeScript, Vite, Tailwind, ECharts and echarts-gl, framer-motion · FastAPI, DuckDB, pandas, statsmodels, scikit-learn · Google Gemini · openWakeWord

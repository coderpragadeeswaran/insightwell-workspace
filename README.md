# Insightwell

**Drop in the sales sheet you already keep, ask it questions in plain English, and get charts and answers you can check.**

![Tour preview](video/insightwell-v3-preview.gif)

**Full 72-second tour:** [video/insightwell-v3-tour.mp4](video/insightwell-v3-tour.mp4)

> This repository is a showcase: screenshots and a demo video only. The source code is private.

## What it is

Insightwell is an analytics app for shop owners and small teams. It runs on their own computer, or on a small server.
You give it the Excel or CSV export you already have, ask a question the way you would ask a colleague, and get a
sentence, two to four charts and the working behind every number.

![Landing page](screenshots/01-landing--dark.png)

## The problem

Small businesses run on spreadsheet exports from billing software. Those files are messy (title rows, totals, rupees
typed as text, typos, copied rows) and the big tools expect clean tables, a data model and formulas like DAX before
they show anything. Research for this project collected 30 complaints people post on forums and review sites about
analytics tools, with sources. The common ones:

- dashboards get built and then nobody opens them
- a number with no target: is this good or bad?
- two reports, two numbers, and hours spent finding out why
- data goes stale or a source changes, and nobody notices
- the real work still happens in Excel, because exports lose their layout and formulas
- the tools are built for experts

Insightwell now answers 29 of the 30. The one left out on purpose is scheduled email: nothing leaves the computer
without the owner's permission, so the brief stays in the app and can be downloaded instead.

## What it does

| | |
|---|---|
| **Cleans the file and shows its work** | Finds the header row, drops title and total rows, reads Indian number formats and day-first dates, merges stray spellings and removes copied rows. Every step can be switched off, with a quality score before and after |
| **Answers in plain English** | Typed or spoken. Every number is computed by a database engine from the rows, never written by the AI. With Gemini keys a team of six AI roles plans and writes; with none, a built-in analyst answers |
| **What changed since you last looked** | A short brief of the few changes worth attention, with targets, pace to the month's end and a list of what is slipping |
| **Reconcile two numbers** | When the accountant's figure and the app's disagree, it builds a bridge from one to the other, one cause at a time, with the rows behind each step |
| **Did it work?** | Compares the store or product you changed with similar ones that didn't change, before and after the date, with a likely range |
| **Business lenses** | 80/20 and A/B/C classes, cohort retention, customer groups, peer benchmark, a sales funnel and products bought together, suggested from the file's own columns |
| **Pivots and a living Excel file** | Pivot tables with drill-down to rows, and Excel exports whose totals are real formulas |
| **Honesty checks** | A badge under each chart when it could mislead: a cut axis, a partial last period, a few rows behind a bar, or a trend that reverses inside every group |
| **Tamil and Hindi** | Any answer explained in either language, with the numbers held fixed |
| **Find anything** | One search across boards, answers, datasets, columns, glossary terms, notes and targets |

## What is new compared with Power BI and Tableau

Honestly: Power BI and Tableau are far bigger. They have hundreds of data connectors, enterprise sharing and
permissions, very large data, mature visuals, and AI features such as key influencers, Q&A, Copilot summaries,
Explain Data and Tableau Pulse digests. Insightwell does not try to match them on scale.

What it does differently:

- **Messy files without setup.** Cleaning runs by itself and is shown as a recipe you can undo, instead of steps you
  build by hand in Power Query.
- **Numbers you can trace.** Click a number in a sentence and see the rows and query behind it. No tool we found ties
  a number in generated text back to its records.
- **Misleading-chart checks with a fix.** Research prototypes test charts this way; we found no BI tool that ships it
  per chart, with the honest version one click away.
- **A reconciler and "did it work?"** We found no tool that explains the gap between two numbers as a bridge, or
  checks a business change against similar groups.
- **Indian context.** Rupees in lakh and crore, day-first dates, 4-4-5 retail calendars and financial years from
  April, Tamil and Hindi.
- **Free and local.** No per-viewer licence; the data stays on the owner's computer.

## Design

The look was reviewed against a checklist of signs of a template-made site and rebuilt: a top bar with four groups
(Ask, Data, Explore, Watch) instead of a chat-style sidebar, Fraunces for headings and Atkinson Hyperlegible (drawn
for low-vision readers) for text, six warm themes that pass a WCAG AA contrast test, a hand-drawn icon set, and a
phone layout with a bottom bar. Every effect can be turned down.

## Security and privacy

Argon2id passwords, two-step sign-in with any authenticator app, sessions you can see and end, lockouts after wrong
passwords, roles (owner, admin, member, viewer) with invite codes, protection against cross-site requests, strict
security headers, AES-256-GCM encryption of uploads and keys on disk, an audit log, and a privacy page to switch the AI
off, set how long things are kept, download everything or delete the account. Plans and billing (Razorpay in test
mode, GST invoices) and a free deployment path with HTTPS and backups are ready for when it goes online.

## Screens

| | |
|---|---|
| ![Cleaning a messy upload](screenshots/04-upload-cleanup--light.png) | ![An answer](screenshots/06-answer--dark.png) |
| **A messy export, cleaned**, with every step shown and a quality score | **An answer** with its working and target bands |
| ![What changed](screenshots/08-what-changed--light.png) | ![Targets and act-on](screenshots/09-targets-and-act-on--dark.png) |
| **Since you last looked** | **Targets with four levels**, and what is slipping |
| ![Data model](screenshots/11-data-model--light.png) | ![Pivot table](screenshots/14-pivot--dark.png) |
| **Joining two files** on the column they share | **Pivot table** with heat shading |
| ![Cohorts](screenshots/16-lens-cohorts--light.png) | ![Funnel](screenshots/18-lens-funnel--dark.png) |
| **Cohort retention** | **Funnel**: where orders drop out |
| ![Bought together](screenshots/19-lens-bought-together--light.png) | ![Reconcile numbers](screenshots/20-reconcile--dark.png) |
| **Products bought together** | **Why two numbers don't match** |
| ![Did it work?](screenshots/22-did-it-work--light.png) | ![Find anything](screenshots/23-find-anything--dark.png) |
| **Did the new billing counter work?** | **Find anything** |
| ![Plans](screenshots/29-plans--light.png) | ![Account security](screenshots/31-account-security--dark.png) |
| **Plans** in test mode | **Two-step sign-in and sessions** |

<img src="screenshots/43-phone-what-changed--dark.png" alt="The brief on a phone" width="320">

**The brief on a phone.**


The sample file is a made-up year of sales for three stores in Tamil Nadu, about 33,000 bill lines, written with the
mess real exports have.

## Tech stack

| Layer | Tools |
|---|---|
| Web app | React 19, TypeScript, Vite, Tailwind, ECharts (with WebGL for 3D), framer-motion, zustand |
| Server | Python, FastAPI, DuckDB, pandas, statsmodels, scikit-learn |
| Files and reports | openpyxl (Excel with formulas), reportlab (PDF), python-pptx (PowerPoint) |
| AI | Gemini API, optional; a six-role team with automatic rotation across keys and models |
| Security | argon2-cffi, cryptography (AES-256-GCM), time-based one-time codes |
| Payments | Razorpay in test mode, with a built-in payment simulator |
| Hosting | Docker, an Oracle Cloud free VM or Render with Neon, HTTPS, backups, GitHub Actions |
| Quality | 826 backend tests and 198 frontend tests, a WCAG AA contrast test for every theme |

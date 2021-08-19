# RAIS Sports Analysis System — NBS TV & NTV Uganda (SUPL & EPL)

> **Note:** The full source code is private and not publicly hosted here. However, I'm happy to walk through the codebase privately on demand for technical interviews or educational purposes.

## Overview
**RAIS** enables presenters and sports trainers to bring sports to life, with tailored features highlighting key aspects of competitions including games, teams, and players. Built between **2017 and 2021**, the system evolved across multiple broadcast cycles—starting with the **StarTimes Uganda Premier League (SUPL)** and later expanding to cover the **English Premier League (EPL)**—deployed across both **NBS TV** and **NTV Uganda** studio workflows.

### Demo Walkthrough
Recorded and presented personally by me — walking through the live **RAIS** interface, tactical formations, match summaries, and producer workflows:

[![RAIS Sports Analysis System — Demo Walkthrough (Recorded & Presented by Me)](https://img.youtube.com/vi/Y3AFLaZp4T4/hqdefault.jpg)](https://www.youtube.com/watch?v=Y3AFLaZp4T4)

> *Click the thumbnail above to watch the full walkthrough on YouTube (recorded and presented by me).*

### Presenting to StarTimes & NBS TV Teams
![Presenting RAIS to StarTimes and NBS TV Teams](screenshots/nbs_supl_4.png)
*Live system presentation and onboarding session demonstrating RAIS workflows to the **StarTimes Uganda** and **NBS TV** broadcast teams.*

## Notable Users & Broadcasters
* **Mujib Kasule** *(Proline FC Director)* — Used RAIS for live tactical and match analysis at **NBS TV**
* **David Lumansi** — Used RAIS for live sports broadcast analysis at **NTV Uganda**
* Additional sports presenters, producers, coaches, and trainers across live broadcast and coaching environments

## Studio Screenshots

| ![RAIS Sports Analysis — Match Summary & Formations](screenshots/nbs_supl_1.png) | ![RAIS Sports Analysis — Head-to-Head & Video Area](screenshots/nbs_supl_2.png) | ![RAIS Sports Analysis — Fixtures & Producer Backend](screenshots/nbs_supl_3.png) |
|---|---|---|
| **Match Summary & Formations:** Interactive tactical boards, lineups, and key match stats prepared for on-air punditry. | **Head-to-Head & Video Area:** Integrated comparison stats paired with video playback controls for live studio breakdowns. | **Producer Backend & Fixtures:** Content management interface for producers and coaches to upload assets, fixtures, and sponsored media. |

## Core Features
* **Match Summary & Live Stats:** Real-time display of scores, key events, team metrics, and player highlights.
* **Formations & Tactical Board:** Visual lineup and formation breakdowns tailored for presenters and coaches.
* **Integrated Video Area:** Seamless playback area for analyzing match clips alongside statistical overlays.
* **Head-to-Head (H2H) Statistics:** Historical and season-by-season comparison modules for teams and competitions.
* **Fixtures Management:** Upcoming and completed fixture schedules across multiple leagues (SUPL, EPL, and others).
* **Producer & Coach Backend:** Role-based upload interface to manage match media, talking points, and **sponsored material** for broadcast compliance.

## Tech Stack
* **Backend & APIs (PHP & MySQL / PDO):** Powers the core server-side logic, relational storage for leagues/fixtures/H2H stats, producer upload portals, and role-based access control.
* **Data Automation & Feeds (Python):** Used for automated fixture ingestion scripts, external league data parsing (SUPL & EPL), and pre-match statistical aggregation jobs.
* **Frontend & Studio Display (JavaScript, AJAX, HTML5, CSS3, Highcharts):** Delivers responsive, high-contrast studio dashboards, interactive formation boards, real-time score updates without page reloads, and broadcast-ready charts.
* **Cloud & Media Hosting (AWS):** Reliable cloud infrastructure and object storage patterns for hosting media assets, video clips, sponsored graphics, and automated database backups during peak matchdays.
* **Data Layer:** Structured JSON APIs, caching, and media asset management.

## Documentation
* [System Architecture](docs/architecture.md)
* [Database Schema (Sanitized)](docs/database-schema.md)
* [Evolution Timeline (2017–2021)](docs/milestones/changelog.md)

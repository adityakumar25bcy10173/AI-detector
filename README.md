# AI Early Detector

<p align="center">
  <strong>An educational health-screening interface for exploring symptom questionnaires.</strong><br/>
  Cancer and arthritis screening flows with progress tracking, spoken questions, and downloadable summaries.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18"/>
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Vitest-Testing-6E9F18?logo=vitest&logoColor=white" alt="Vitest"/>
</p>

> **Important health notice:** This is an educational questionnaire prototype, not a medical device, diagnostic system, or clinically validated risk calculator. It does not use a trained AI/ML model to diagnose disease. Scores are simple questionnaire-based indicators and must not be used to rule a condition in or out, delay care, or make treatment decisions. Please consult a qualified healthcare professional about symptoms or screening.

---

## Overview

AI Early Detector is a React-based prototype that demonstrates how guided health questionnaires can be presented through a simple web interface. Users can explore two screening flows:

- **Cancer awareness questionnaire** — a set of 15 general symptom and risk-factor questions.
- **Arthritis awareness questionnaire** — a set of 15 joint-symptom and risk-factor questions.

The experience includes question progress, browser text-to-speech for reading questions aloud, a questionnaire score summary, and PDF report export.

## Features

- **Guided questionnaires:** one question at a time, with multiple-choice answers.
- **Progress feedback:** shows the current question and completion progress.
- **Read-aloud support:** uses the browser's Web Speech API when available.
- **PDF summaries:** exports a basic questionnaire summary using jsPDF.
- **Separate screening routes:** dedicated Cancer and Arthritis pages.
- **Responsive UI:** React components styled with Tailwind CSS and reusable UI primitives.
- **Admin concept screen:** a static dashboard mock-up for demonstrating a possible reporting interface.

## Application Routes

| Route | Description |
|---|---|
| `/` | Home page and screening options |
| `/cancer` | Cancer awareness questionnaire |
| `/arthritis` | Arthritis awareness questionnaire |
| `/admin` | Static admin dashboard concept |

## Tech Stack

| Area | Tools |
|---|---|
| UI | React 18, TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS, shadcn/ui-style components |
| Routing | React Router |
| Data fetching utilities | TanStack Query |
| Icons | Lucide React |
| PDF export | jsPDF |
| Notifications | Sonner and custom toaster |
| Tests | Vitest, Testing Library, jsdom |

---

## Getting Started

### Prerequisites

- Node.js 20 or later
- npm

### 1. Clone the repository

```bash
git clone https://github.com/adityakumar25bcy10173/AI-detector.git
cd AI-detector
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Vite prints the local development URL in the terminal.

### 4. Create a production build

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

---

## Quality Checks

Run the available checks:

```bash
npm run lint
npm test
npm run build
```

- `lint` runs ESLint.
- `test` runs the Vitest test suite once.
- `build` checks and bundles the application for production.

---

## Project Structure

```text
AI-detector/
├── public/                 # Static assets
├── src/
│   ├── components/         # Shared UI and page components
│   │   └── ui/             # Reusable interface primitives
│   ├── hooks/              # Shared React hooks
│   ├── lib/                # Utility functions
│   ├── pages/
│   │   ├── Index.tsx       # Home page
│   │   ├── Cancer.tsx      # Cancer questionnaire
│   │   ├── Arthritis.tsx   # Arthritis questionnaire
│   │   ├── Admin.tsx       # Static admin concept
│   │   └── NotFound.tsx    # 404 page
│   ├── test/               # Test setup and examples
│   ├── App.jsx             # App providers and route configuration
│   └── main.tsx            # React entry point
├── index.html
├── package.json
└── vite.config.js
```

## Current Limitations & Next Steps

This repository is a prototype, so some capabilities are intentionally incomplete:

- The questionnaire scores are rule-based weights, not outputs from a trained or clinically validated model.
- The admin page currently displays hard-coded sample statistics and reports; it is not connected to a backend or real users.
- The hospital lookup code contains a placeholder Google Places API key and a browser-side proxy request. It needs a secure backend integration and proper API-key restrictions before it can work reliably.
- The Report Checker card is a visual placeholder and does not currently provide a report-upload workflow.
- Questionnaire responses and generated reports are not backed by a secure user account or persistent medical-record service.

Potential future improvements include accessible form controls, reviewed and sourced questionnaire content, robust validation and unit tests, a secure backend for hospital discovery, and a privacy-conscious report history. Any clinical use would require qualified medical review and appropriate validation.

## Privacy & Responsible Use

- Do not enter real patient details or sensitive medical information.
- Do not treat the displayed score or label as a diagnosis or clinical risk prediction.
- Browser speech support depends on the user's device and browser.
- The current admin figures are sample UI data, not actual service metrics.

---

## Author

**Aditya Kumar**  
[GitHub Profile](https://github.com/adityakumar25bcy10173)

<p align="center">
  Built as a learning project to explore React interfaces and responsible health-information UX.
</p>

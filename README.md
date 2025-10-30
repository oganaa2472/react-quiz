# React + Vite

This repository contains a small React quiz app bootstrapped with Vite. It demonstrates managing global state using a reducer and the Context API, plus a simple questions dataset.

## Quick start

Prerequisites: Node.js (18+) and npm or yarn installed.

Install and run locally:

```bash
# from project root
cd react-quiz
npm install
npm run dev
```

Open http://localhost:5173 in your browser.

## Project structure

- `src/` - application source
	- `components/` - React UI components
	- `contexts/QuizContext.jsx` - reducer + Context provider
	- `data/questions.json` - sample questions used by the app
	- `main.jsx` - app entry and provider wiring

## How state is managed (reducer + Context)

This app uses a single reducer to keep quiz state (questions, current index, answers, points, timer). The reducer lives in `src/contexts/QuizContext.jsx` and is exposed via the `QuizProvider` which wraps the app in `src/main.jsx`.

Why this pattern?
- Centralized state makes it easy for multiple components (Question, Timer, Progress, FinishScreen) to read and dispatch actions without prop-drilling.
- The reducer provides a clear list of actions (e.g., `dataReceived`, `start`, `newAnswer`, `nextQuestion`, `finish`, `restart`, `tick`) and keeps update logic in one place.

Quick note about the timer (`tick`): the reducer correctly computes the new `secondsRemaining` and finishes the quiz when the timer reaches zero.

## Common development tasks

- Start dev server: `npm run dev`
- Open production build locally:

```bash
npm run build
npx serve dist
```

## Tests and linting

No tests are included by default. You can add ESLint / Prettier or unit tests as needed.

## How to extend

- Add user authentication (localStorage or external auth)
- Persist high scores to a backend
- Replace local `questions.json` with a fetch to a real API

If you want, I can:
- Add a more detailed README explaining each reducer action and the shape of the state
- Create a small set of unit tests for the reducer (Jest)
- Add TypeScript conversion

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
# react-quiz

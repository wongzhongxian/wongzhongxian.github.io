# AGENTS.md

Shared instructions for AI coding agents (Claude Code, Google Antigravity, and others) working in this repo.

## Overview

This is Wong Zhong Xian's personal portfolio website: a single-page React app that shows their projects, skills and interests as a CS undergrad at NUS. It has an interactive command-line terminal that visitors can "query" for background, projects and skills, a Wordle-style game called Lordle, project pages with image galleries, and a dark/light mode toggle. It was bootstrapped with Create React App, styled with Tailwind CSS, and is hosted on GitHub Pages at https://wongzhongxian.github.io.

## Commands

Run all commands from the repo root.

| Task | Command |
| --- | --- |
| Install dependencies | `npm install` |
| Run dev server (http://localhost:3000) | `npm start` |
| Run tests once (non-interactive) | `CI=true npm test` |
| Run tests in watch mode | `npm test` |
| Lint | `npx eslint src` |
| Production build (outputs to `build/`) | `npm run build` |
| Deploy to GitHub Pages | `npm run deploy` |

- The project has no formatter (no Prettier or similar). Don't add one without asking.
- `npm start` and `npm run build` also show ESLint warnings, using the `react-app` and `react-app/jest` configs from `eslintConfig` in `package.json`.
- Never run `npm run eject`. It can't be undone.

## Deployment

- The live site is served from the **`gh-pages` branch**, not `main`. Pushing to `main` does not update the site.
- `npm run deploy` runs `predeploy` (`npm run build`) and then `gh-pages -d build`, which pushes `build/` to the `gh-pages` branch.
- Deploying publishes the site to the public internet, so only deploy when the user asks.

## Tech stack

- React 19 with `react-scripts` 5 (Create React App), plain JavaScript (no TypeScript)
- Tailwind CSS 3 (`tailwind.config.js` scans `./src/**/*.{js,jsx,ts,tsx}`)
- Jest and React Testing Library (`@testing-library/react`, `@testing-library/jest-dom`), run through `react-scripts test`
- `gh-pages` for deployment

## Project structure

```
public/            Static HTML shell (index.html), manifest.json, robots.txt
src/
  index.js         Entry point; mounts <App /> in React.StrictMode
  index.css        Tailwind directives (@tailwind base/components/utilities)
  App.js           The whole site: the App and Lordle components, terminal logic, project data, layout
  App.css          Leftover CRA styles (App.js doesn't import it)
  App.test.js      Smoke test (the only test file)
  setupTests.js    Loads jest-dom matchers
  reportWebVitals.js  CRA web-vitals hook
  pics/            Images imported directly into App.js (profile, project galleries)
tailwind.config.js Tailwind config
postcss.config.js  PostCSS config
build/             Production output (gitignored, never edit by hand)
```

### Architecture

- Everything lives in `src/App.js`. `App` holds all state with React hooks (`useState`, `useEffect`, `useRef`): terminal history and current directory, dark mode, the active project, the gallery image and transitions.
- `Lordle` is a separate component in the same file. It receives `isDarkMode` as a prop.
- Custom keyframe animations and the `.hide-scrollbar` utility are defined in the `customStyles` template string in `App.js` and injected as a `<style>` tag.
- Images are imported as ES modules from `src/pics/` (e.g. `import breakmapPic1 from './pics/breakmap1.jpg'`).
- There's no router or backend. Navigation is driven by state (e.g. `activeProject`) and scrolling to sections.

## Coding conventions

Follow the patterns already in `src/App.js`:

- Use function components written as arrow functions (`const Lordle = ({ isDarkMode }) => { ... }`), with `export default` at the bottom of the file.
- Naming: components are PascalCase, variables and functions are camelCase, constant data is UPPER_SNAKE_CASE (e.g. `LORDE_WORDS`), and image imports are camelCase with a numeric suffix (`profilePic1`).
- Style with Tailwind utility classes in `className`. Put dark/light variants in template-literal conditionals on `isDarkMode`, e.g. `${isDarkMode ? 'bg-slate-800' : 'bg-white'}`. Don't add new CSS files for component styling.
- The code uses 2-space indentation, single quotes in JS, and semicolons.
- Put new images in `src/pics/` using lowercase names and numbered variants (`projectname1.jpg`), and import them at the top of `App.js`.
- ESLint must pass with no warnings (`npx eslint src`).

## Tests

- Tests sit next to the source as `*.test.js` and run through Jest with jsdom. jest-dom matchers are loaded in `src/setupTests.js`.
- `src/App.test.js` has one smoke test that checks `<App />` renders without crashing. It must keep passing.
- The site is due for a major restructure, so don't write detailed UI tests yet. Once the new structure settles, add tests for stable logic such as the terminal commands and the Lordle game.

## Definition of done

Before saying a task is done:

1. `npx eslint src` passes.
2. `CI=true npm test` passes.
3. `npm run build` succeeds.
4. For visual changes, check the result in `npm start` in both dark and light mode.

## Workflow rules

- Run the tests and the linter before saying a task is done, and report any failures honestly.
- Keep changes small and focused. Don't reformat, restyle or rewrite unrelated code. `App.js` is large, so edit only the parts you need.
- Ask first before you:
  - add, remove or upgrade dependencies (`package.json` / `package-lock.json`)
  - change build, lint, Tailwind, PostCSS or deploy config, or add CI workflows
  - touch secrets or any `.env*` files
  - run `npm run deploy` or push to `gh-pages`
- Update the docs (`README.md` and this file) when behaviour, features, commands or structure change.

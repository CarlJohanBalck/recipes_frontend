# CLAUDE.md — recipes_frontend

AI assistant guidance for working in this repository.

## Project Overview

A React 17 single-page application for recipe selection and automated grocery list generation. Users browse recipes, select what they want to cook, and the app sends the selection to a backend service that produces a sorted shopping list. There is also a management UI for adding new recipes and ingredients to the database.

The UI is in Swedish.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 17 (mix of class and functional components) |
| Routing | React Router v6 |
| State | `useReducer` / `useState` (Redux is installed but **not used**) |
| Styling | Materialize CSS (CDN), SASS, global `index.css` |
| Animations | react-lottie (Lottie JSON files in `src/assets/`) |
| Icons | react-icons, Material Icons (Google Fonts CDN) |
| Build | Create React App (`react-scripts` 4) |
| Testing | Jest + @testing-library/react |
| Mock API | json-server (`json-mock-api/`) |
| Deployment | Docker (multi-stage) → Docker Hub or AWS ECR |
| CI/CD | GitHub Actions (`.github/workflows/test-build-and-deploy.yml`) |

## Repository Structure

```
recipes_frontend/
├── src/
│   ├── App.js                  # Root class component, defines routes
│   ├── index.js                # React entry point
│   ├── index.css               # Global styles
│   ├── config.js               # API endpoint configuration (hardcoded URLs)
│   ├── App.test.js             # Only existing test
│   ├── setupTests.js           # Jest setup (jest-canvas-mock for Lottie)
│   ├── components/
│   │   ├── Recepies.jsx        # Main recipe browsing/selection page
│   │   ├── AddRecipe.jsx       # Recipe & ingredient management page
│   │   ├── Card.js             # Individual recipe card
│   │   ├── Navbar.js           # Top navigation bar
│   │   ├── RecipeInput.jsx     # Form for adding a new recipe
│   │   ├── IngredientsInput.jsx # Form for adding a new ingredient
│   │   └── ShoppingCart.jsx    # Shopping cart (minimal/stub implementation)
│   └── assets/                 # Lottie animation JSON files
│       ├── loading.json
│       ├── upload.json
│       ├── done.json
│       ├── error.json
│       ├── prepare-food.json
│       └── download.json
├── public/                     # Static HTML, manifest, robots.txt
├── json-mock-api/
│   └── src/db.json             # Mock data: 40+ Swedish recipes + grocery list
├── nginx/
│   └── nginx.conf              # Nginx config for production container
├── .github/workflows/
│   └── test-build-and-deploy.yml
├── Dockerfile                  # Multi-stage build: Node 14 → Nginx Alpine
└── package.json
```

## Routes

| Path | Component | Purpose |
|---|---|---|
| `/` | `Recepies` | Browse and select recipes |
| `/addRecipe` | `AddRecipe` | Add new recipes / ingredients |
| `/login` | (commented out) | Google OAuth — incomplete |

## API Configuration

All backend URLs are hardcoded in `src/config.js`. No `.env` files are committed.

```javascript
config.pi_address              = "http://127.0.0.1:5002"
config.pi_get_recepies         = ".../Siri/Recipes"
config.pi_get_ingredients      = ".../Siri/Ingredients"
config.pi_get_units            = ".../Siri/Units"
config.pi_get_recipe_ingredients = ".../Siri/RecipeIngredients"
config.pi_post_selection       = ".../Siri/ReactRecipes"
config.pi_post_add_recipe      = ".../Siri/AddRecipe"
config.pi_post_add_ingredient  = ".../Siri/AddIngredient"
config.mock_api                = "http://localhost:3000/"
```

When changing API targets, edit `src/config.js` directly. Do not introduce environment variable indirection unless you also update all consumers and the Docker build.

## Development Commands

```bash
npm install        # Install dependencies
npm start          # Start CRA dev server on http://localhost:3000
npm test           # Run Jest (watch mode)
npm run build      # Production build into /build
```

### Running the mock API

```bash
cd json-mock-api
npm install        # if not already done
npx json-server --watch src/db.json --port 3000
```

## State Management Pattern

Complex components use `useReducer`. All dispatched actions follow the pattern:

```javascript
dispatch({ type: 'action_name', payload: data });
```

Redux and Redux Toolkit are installed (`package.json`) but are **not wired up** — there is no store, no reducers directory, and no `Provider` in the app. Do not add Redux usage without explicit instruction. Keep state local via `useReducer`/`useState`.

## API Call Pattern

All HTTP requests use the native `fetch` API (no axios):

```javascript
const requestOptions = {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
};
fetch(url, requestOptions)
    .then(res => res.json())
    .then(json => dispatch({ type: 'success', payload: json }))
    .catch(err => dispatch({ type: 'failure', payload: err }));
```

## Recipe Data Format

Recipes are stored/returned as arrays:

```
[id, name, ingredient1, ingredient2, ..., imageUrl]
```

The `Card.js` component and `Recepies.jsx` reducer both rely on this shape. Changing the format requires updating both.

## Code Conventions

- **File extensions**: `.js` for simple components, `.jsx` for components with hooks
- **Component naming**: PascalCase (`AddRecipe`, `Recepies` — note the intentional typo in the existing codebase)
- **Function naming**: camelCase (`confirmSelection`, `addToList`)
- **CSS classes**: kebab-case, Materialize CSS class names used extensively
- **Data fetching**: always in `useEffect` with `[]` dependency (runs once on mount)
- **Class vs functional**: `App.js` is a class component; all others are functional — preserve this as-is unless refactoring is explicitly requested

## Testing

- Tests live in `src/` alongside source files (CRA convention)
- Only one test currently exists: `App.test.js` renders `<Recepies>` and checks for Swedish loading text
- `setupTests.js` imports `jest-canvas-mock` — required because Lottie animations use canvas; **do not remove this import**
- Run tests before committing: `npm test -- --watchAll=false`

## CI/CD Pipeline

The GitHub Actions workflow (`.github/workflows/test-build-and-deploy.yml`) runs on push to `main` or manual dispatch:

1. **Test** — Node 14, `npm install`, `npm test`
2. **Docker Hub push** — builds and pushes `carl0222/recipes_frontend_amd64:latest` (requires `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` secrets)
3. **AWS ECR push** — builds and pushes to `637423359249.dkr.ecr.us-east-1.amazonaws.com` (requires AWS credential secrets)

Jobs 2 and 3 depend on job 1 passing. Always ensure tests pass locally before pushing to `main`.

## Docker

Two-stage Dockerfile:

1. **Build stage**: `node:14`, runs `npm install && npm run build`
2. **Runtime stage**: `nginx:alpine`, serves `/app/build`, SPA routing via `try_files $uri $uri/ /index.html`

Exposes port 80.

## Known Tech Debt

- **Redux installed but unused** — `redux`, `@reduxjs/toolkit`, `react-redux` are in `package.json` with no usage in source code
- **Google OAuth incomplete** — `@react-oauth/google` is installed and the `/login` route is commented out in `App.js`
- **`ShoppingCart.jsx` is a stub** — component exists but has minimal implementation
- **Hardcoded API URLs** — `config.js` has no environment-variable support; switching environments requires editing the file
- **Mixed component styles** — `App.js` is a class component while all others are functional; new components should be functional
- **`Recepies` typo** — the component, file, and route are all named with this spelling; keep it consistent rather than renaming

## Important Notes for AI Assistants

- Do not rename `Recepies` to `Recipes` — it is used consistently throughout the codebase and renaming would break imports
- Do not introduce Redux usage unless explicitly asked
- Do not add TypeScript unless explicitly asked (no tsconfig exists)
- Preserve the Swedish UI text — do not translate to English
- The `jest-canvas-mock` import in `setupTests.js` is load-bearing for Lottie tests; do not remove it
- When adding new API endpoints, add them to `src/config.js` following the existing pattern
- New React components should be functional with hooks, not class components

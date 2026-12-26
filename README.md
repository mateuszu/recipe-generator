# Recipe Generator

Pick what you have in the kitchen and get recipes that use all of it. Set a limit on the number of ingredients to leave out the ones that need a long shopping list.

![Recipes found for the chosen ingredients](docs/screenshot.jpg)

Recipes and photos come from [TheMealDB](https://www.themealdb.com).

## What it does

- Finds recipes that contain every ingredient you choose.
- Limits results to recipes with at most 1 to 20 ingredients.
- Shows amounts and instructions in a window you can page through with the arrow keys.
- Remembers your ingredients and the last results in the browser.

## Stack

React 18, TypeScript, Vite, TanStack Query, Tailwind CSS and Framer Motion. Tested with Jest and Testing Library.

## Run it

```sh
npm install
npm run dev
```

| Command | What it does |
| --- | --- |
| `npm run build` | Checks the types and builds the app |
| `npm test` | Runs the tests |
| `npm run lint` | Runs ESLint |

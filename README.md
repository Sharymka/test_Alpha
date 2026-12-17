# Cat Catalog

A test assignment: a small product catalog on Next.js, where the products are cats from [TheCatAPI](https://thecatapi.com).

## Features

- Product list with pagination and a favorites filter
- Like and delete buttons on each card
- Product page, plus create and edit forms with validation
- Static export with `generateStaticParams` and deployment to GitHub Pages through GitHub Actions

## Stack

Next.js (App Router), TypeScript, Redux Toolkit, MUI.

## Run locally

You need a free API key from [thecatapi.com](https://thecatapi.com).

```bash
npm install
echo "NEXT_PUBLIC_CAT_API_KEY=your_key" > .env.local
npm run dev
```

Then open http://localhost:3000.

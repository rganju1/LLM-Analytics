[README.md](https://github.com/user-attachments/files/35695734/README.md)
# LLM Pulse

A responsive LLM analytics dashboard built with React + Vite. Compare model catalog entries and manually track token usage and estimated spend in one place.

## Features

- **Overview dashboard** — tracked spend, token totals, daily spend chart and provider breakdown.
- **Model explorer** — search and filter a sample catalog by provider; compare input/output token rates, context window and profile.
- **Usage tracker** — add dated input/output token records; estimated cost is calculated from the selected catalog rates.
- **Local-first storage** — usage entries persist in browser `localStorage`; no account or backend required.
- **Responsive UI** — desktop sidebar and mobile navigation.

## Important data notes

This repository ships with **illustrative sample data** so the app works immediately. Model prices, context windows and benchmark indices in `src/data/models.js` are not live quotes and should not be treated as authoritative. Provider prices and model availability change frequently. Verify current pricing with each provider before making purchasing or routing decisions.

The usage tracker is **manual**. It does not connect to provider billing APIs, collect API keys, or synchronize data between devices. Sample usage entries are included to demonstrate the charts; clear them in the Usage Tracker when you start using your own records.

## Requirements

- Node.js 18.18+ (Node 20 LTS recommended)
- npm

## Run locally

```bash
git clone https://github.com/YOUR_USERNAME/llm-pulse.git
cd llm-pulse
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

## Production build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`.

## Customize the model catalog

Edit `src/data/models.js`. Each model uses this shape:

```js
{
  id: 'provider-model-id',
  name: 'Display name',
  provider: 'Provider',
  input: 1.00,       // USD per 1 million input tokens
  output: 4.00,      // USD per 1 million output tokens
  context: '128K',
  category: 'General',
  quality: 85,       // Optional illustrative index displayed in UI
  speed: 'Fast'      // Descriptive label, not a measured latency
}
```

The usage calculator uses the `input` and `output` values:

`estimated cost = input tokens / 1,000,000 × input rate + output tokens / 1,000,000 × output rate`

Keep the units consistent and include a source/date for any real pricing data you add.

## Publish to GitHub

1. Create a new **public** repository on GitHub named `llm-pulse` (do not initialize it with a README if you already have this project locally).
2. In this project directory, run:

```bash
git init
git add .
git commit -m "Initial commit: LLM Pulse dashboard"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/llm-pulse.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## Deploy free with Vercel

1. Push the project to GitHub.
2. Sign in to Vercel and choose **Add New → Project**.
3. Import the `llm-pulse` GitHub repository.
4. Vercel should detect Vite automatically. Use:
   - Framework preset: `Vite`
   - Build command: `npm run build`
   - Output directory: `dist`
5. Click **Deploy**. Future pushes to `main` trigger deployments.

Alternative: **Netlify** — import the repository, set build command to `npm run build`, and publish directory to `dist`.

## Project structure

```text
llm-pulse/
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── styles.css
    └── data/
        └── models.js
```

## Roadmap

- Provider pricing data with source links and last-updated timestamps
- Optional API integrations through secure server-side functions
- CSV import/export
- Team workspaces and cloud persistence
- Real benchmark and latency ingestion

## Security

Do not put provider API keys in frontend code or commit secrets to Git. If you add live provider integrations, route requests through a backend/serverless function and store secrets in the hosting provider's environment variables.

## License

MIT — see [LICENSE](LICENSE).

# Lithos

A mining research app for screening projects and companies, building watchlists and questioning technical reports with AI.

[Demo video](https://www.youtube.com/watch?v=X2_BryBCPTg)

![The Lithos global projects screener](docs/screenshot.png)

## What it does

- Screen mining projects and companies with filters, sortable columns and watchlists.
- Open a project to see its financial and resource figures, or compare projects side by side.
- See projects on a map and a 3D globe.
- Read technical PDFs and web documents next to AI-extracted highlights.
- Upload your own documents and chat with them in the context of a project.
- Follow mining news and run mining-focused web searches.

## How it works

I built this as CTO and co-founder of Lithos. It is a Next.js dashboard on top of Supabase, which holds the project and company records, watchlists and extracted highlights. Document routes pull the text out of a PDF or web page and ask OpenAI for structured highlights. The chat pulls in the project's data and any documents you give it before answering. Firecrawl powers web search.

## Stack

Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui, TanStack Table, Supabase, OpenAI, Firecrawl, Mapbox, Three.js.

## Run it locally

```bash
git clone https://github.com/anishkganesh/lithos-mining.git
cd lithos-mining
npm ci
cp .env.example .env.local   # then fill in your keys
npm run dev
```

Open http://localhost:3000 and sign up. You need a Supabase project with the migrations in `supabase/migrations/` applied. `npm run populate:companies` and `npm run populate:projects` load data; read those scripts first, because they write to your database.

## Notes

- AI highlights and analysis are research aids. Check them against the original report.
- Some screens fall back to example data when a service isn't configured.
- There are no automated tests.

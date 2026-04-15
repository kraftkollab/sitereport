# SiteReport

AI-powered job site inspection reports for contractors. Fill in a few fields, get a professional report in 60 seconds.

## Deploy to Vercel

1. Push this repo to GitHub
2. Import the repo on vercel.com
3. Add environment variable: `ANTHROPIC_API_KEY` = your key
4. Deploy

## Project structure

```
sitereport/
├── api/
│   └── generate.js      # Serverless function (holds API key)
├── public/
│   └── index.html       # Landing page + demo
├── vercel.json          # Routing config
└── README.md
```

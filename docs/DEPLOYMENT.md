# Deployment Guide

This guide covers building and deploying **SkillGrad** to production.

## Production Build

Install dependencies and build the static bundle:

```bash
npm install
npm run build
```

You can preview the compiled output locally with:

```bash
npm run preview
```

## Vercel Deployment

The repository includes a `vercel.json` configuration file for seamless hosting on Vercel.

1. Connect the `SATADRU-07/SkillGrad` repository in your Vercel dashboard.
2. Confirm the framework preset is detected as **Vite**.
3. Use the default settings:
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Trigger a deployment on the `main` branch.

## Environment Checklist

- Ensure all required environment variables (if Firebase is enabled) are configured in Vercel Project Settings.
- Never commit `.env` files or service credentials to the repository.
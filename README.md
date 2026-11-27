# Render Orchestration Pipeline

This repository contains an automated pipeline that coordinates specialized agents to fetch assets, run a rendering step, validate the results, and deploy to a serverless platform. The pipeline is designed to complete within a 2‑to‑3 hour window.

## Overview
- **Fetcher** – pulls source assets from storage or Supabase.
- **Renderer** – runs the rendering step inside a Docker container.
- **Validator** – uses Playwright to run sanity checks on the generated output.
- **Deploy** – pushes the assets to a server‑less target (e.g., Firebase App Hosting, Cloud Run, or Supabase Edge Functions).

The CI/CD workflow is defined in `.github/workflows/pipeline.yml`.

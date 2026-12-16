# Technical Case Study

## Context

The app needed a public page to explain it.

## Goal

Explain the service clearly and lead into the app.

## Approach

A small React site sharing a domain with the web app.

## Key decisions

- **One domain for site and app.** the site is served at the root and the Flutter web app under /app/, with redirects for sign-in and invitation links.
- **A consistent look in two themes.** colours and spacing come from design tokens in plain CSS.
- **Self-hosted fonts.** fonts are bundled with the site.

## Technology

| Layer | Technology |
|---|---|
| Front end | React 18, React Router, Vite, CSS design tokens |
| Fonts | Fontsource |
| Hosting | Firebase Hosting |

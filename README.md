# MASACO ERP: app development status

The source of the page at https://dev-status.masaco.om. It shows where each custom app of the MASACO ERP
project stands against its plan: as a stage track per app, and as a list.

## What is here

| File | What it is |
|---|---|
| `index.html` | The page. Plain HTML, CSS and a short script; it loads nothing from other sites. |
| `status.json` | The data the page shows. Written by an automated job; do not edit it by hand. |
| `CNAME` | The custom domain for GitHub Pages. |

## How it is updated

`status.json` is built in the project's private repository from its release records and pushed here by a
workflow, after every release change and every deploy. A hand edit of `status.json` is overwritten by the
next run. The date on the page is the day the content last changed.

## Stages

Planned, Design confirmed, Being built, Built, On the test system, In production. The stage of an app is
the furthest place its code has really reached. An app that is installed is not always in daily use yet;
its note says so.

The apps themselves are not public.

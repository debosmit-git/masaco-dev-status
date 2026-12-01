# MASACO ERP: app development status

The source of the page at https://dev-status.masaco.om. It shows where each custom app of the MASACO ERP
project stands against its plan: as a stage track per app, and as a list.

## What is here

| File | What it is |
|---|---|
| `index.html` | The page. Plain HTML, CSS and a short script; it loads nothing from other sites. |
| `status.json` | The data the page shows. Written by an automated job; do not edit it by hand. |
| `favicon.svg`, `apple-touch-icon.png` | The page's icon: the same mark as in its top bar. |
| `CNAME` | The custom domain for GitHub Pages. |

## How it is updated

`status.json` is built in the project's private repository from its release records and pushed here by a
workflow, after every deploy and once a day. A hand edit of `status.json` is overwritten by the
next run. The page shows the day it was last checked and the day its content last changed.

## What it shows

- **Apps:** each app with its stage: Planned, Design confirmed, Being built, Built, On the test system, In
  production. The stage is the furthest place the app's code has really reached.
- **Features:** each app's features, with the version that first shipped each one. A feature's status follows
  from that version and the deploys; nobody types it.
- **Roadmap:** the same features in four columns: Shipped, Now, Next, Later. It gives an order, not dates.
- **Activity:** what moved, written by the daily check.

An app that is installed is not always in daily use yet; its note says so.

The page is laid out like a workspace in ERPNext, because the apps are ERPNext customisations. It is not an
ERPNext site and has no connection to one.

The apps themselves are not public.

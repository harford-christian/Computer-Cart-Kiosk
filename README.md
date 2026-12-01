# Computer Cart Checkout

A Google Apps Script web app that lets Harford Christian staff reserve, check out and return the
shared computer carts. Each cart is a Google Calendar; every reservation is a calendar event.
(Before June 2026 this repo was a static page that embedded a Google Calendar and a Google Form in
iframes. That version is gone; `index.html` is now the Apps Script UI.)

## Files

| File | What it is |
|---|---|
| `code.gs` | Server code: cart config, domain check, availability, reservations, check-out/in |
| `index.html` | The single-page UI, served by `doGet()` and calling the server via `google.script.run` |
| `appscript.json` | Manifest (V8, calendar + userinfo scopes; web app runs as the deployer, access `DOMAIN`). Apps Script expects the name `appsscript.json` when pushed with clasp. |
| `.github/workflows/static.yml` | Leftover GitHub Pages workflow from the old static page |

## What it does

- **Carts** come from Script Properties: `LIBRARY_CART_ID`, `MOBILE_CART_ID`, `CART_A_ID`,
  `CART_B_ID`, `CART_C_ID` (calendar IDs). Only carts with a property set appear.
- **Availability** by day or by week in one-hour slots from 7:00 AM to 4:00 PM
  (`DAY_START_HOUR` / `DAY_END_HOUR`), plus an embedded month view of each cart's calendar.
- **Reserve** a slot, or a weekly recurring series (for N weeks or until a date).
- **Check out / check in**: any staff member can mark a reservation `CHECKED_OUT` or `RETURNED`
  (the status is stored at the top of the event description, with the teacher's email).
- **Cancel**: only the person who made the reservation can delete it.
- **My reservations**: the signed-in user's upcoming bookings across all carts.
- Every server call requires a signed-in `@harfordchristian.org` account (`assertDomain()`).

## Setup

1. Create one Google Calendar per cart and share each with the `harfordchristian.org` domain
   ("See all event details") so the embedded calendar view works.
2. In the Apps Script project, add the cart calendar IDs as Script Properties (above).
3. Deploy as a web app: execute as the deploying account, access "Anyone in Harford Christian
   School". To ship changes later, update the existing deployment to a new version rather than
   creating a new deployment, so the URL stays the same.

The page allows framing (`XFrameOptionsMode.ALLOWALL`), so it can be shown inside a kiosk or a
portal page.

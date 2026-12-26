# Zernio Tracking Tag for Google Tag Manager

The official Google Tag Manager template for [Zernio](https://zernio.com) server-side tracking. It loads the Zernio tag, which sends your site's conversions server-side to Meta, Google Ads, LinkedIn, TikTok and the other ad platforms connected in Zernio.

## Set it up

1. In Zernio, open **Ads**, **Conversions**, your site, and copy its site key (it starts with `zs_`).
2. In Tag Manager, add a tag from the Community Template Gallery: search for **Zernio Tracking Tag**.
3. Pick **Load the Zernio tag**, paste the site key, and fire it on **All Pages**.
4. Publish the container, then open your site once. The site turns Live in Zernio with that visit.

## Tag types

| Tag type | What it does |
|---|---|
| Load the Zernio tag | Loads the tag. It records page views, reads GA4 dataLayer events (`purchase`, `generate_lead`, `sign_up`, ...) and catches booking and form widgets by itself. |
| Track an event | Sends one event, standard (Purchase, Lead, Schedule...) or custom, with an optional value, currency, order ID and event ID. |
| Identify the visitor | Sends the visitor's email, phone or user ID, which Zernio hashes before any ad platform sees it. |

Do not add a **Track an event** tag for an event your dataLayer already pushes: the tag reads those by itself, and tracking both counts the event twice.

To count an event once when your server also sends it, give both the same event ID: here in **Event ID**, and in `events[].eventId` on [`POST /v2/tracking/events`](https://zernio.com/openapi-v2.json). Send the request to `https://api.zernio.com/v2/tracking/events` with an `Idempotency-Key` header. Reuse the key on retries of that request.

## Docs

- [Install the tracking tag](https://docs.zernio.com/products/server-side-tracking/install)
- [The tag's script API](https://docs.zernio.com/products/server-side-tracking/script)

## License

Apache 2.0, see [LICENSE](LICENSE).

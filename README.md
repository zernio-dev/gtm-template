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

## When your server sends the same event

To avoid counting a conversion twice, match the event name and ID. For example, in **Track an event**, select **Purchase** and set **Event ID** to `order_1234`. On your server, use `Purchase` for `events[].eventName` and `order_1234` for `events[].eventId`.

For [API v2](https://docs.zernio.com/v2/tracking/create-tracking-events), send `POST https://api.zernio.com/v2/tracking/events` from your server.

- In the `Authorization` header, use `Bearer` followed by a space and your API key with ads access. Set `Content-Type` to `application/json`.
- Give each request a unique `Idempotency-Key` header. Reuse it only when retrying the same request with the same body.
- Include `profileId` and an `events` array in the JSON body. Each event needs `eventName`, `eventId`, `eventTime` (Unix seconds) and a `user` object.

If your server already uses [`POST /v1/events`](https://docs.zernio.com/conversions/send-events), keep using the same event name and ID there.

## Docs

- [Install the tracking tag](https://docs.zernio.com/products/server-side-tracking/install)
- [The tag's script API](https://docs.zernio.com/products/server-side-tracking/script)

## License

Apache 2.0, see [LICENSE](LICENSE).

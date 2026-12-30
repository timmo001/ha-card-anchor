# Anchor Card

A custom Home Assistant card for creating stable in-page anchor targets in a dashboard.

> [!WARNING]
> This card is experimental, breaking changes may occur.

<img width="556" height="173" alt="image" src="https://github.com/user-attachments/assets/8294599a-3df1-4a3a-b5b8-7a20f93b5c24" />

<img width="1478" height="1361" alt="image" src="https://github.com/user-attachments/assets/dbb71f91-9822-4ac7-aed9-de798dc099d4" />

<!-- ha-marketplace:exclude-start -->

## Installation

### Marketplace (Recommended)

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=timmo001&repository=ha-card-anchor&category=plugin)

1. Open the repository in the Marketplace with the button above, or add `https://github.com/timmo001/ha-card-anchor` as a custom repository of the type **Dashboard**
2. Select **Install**
3. Reload your browser

The Marketplace adds the dashboard resource for you.

### Manual

1. Download `ha-card-anchor.js` from the [latest release](https://github.com/timmo001/ha-card-anchor/releases/latest)
2. Put it in the `www` folder of your configuration
3. Add `/local/ha-card-anchor.js` as a dashboard resource of the type **JavaScript module**

### Publish to a running Home Assistant (SSH)

Same pattern as `ha-dashboard-maintenance`: copy `.env.example` to `.env`, set `PUBLISH_TARGET` (and optional `PUBLISH_PORT`), then run:

```bash
pnpm publish-to-local
```

This builds, checks `dist/ha-card-anchor.js`, and rsyncs it to `/config/www/community/ha-card-anchor/` on the remote.

<!-- ha-marketplace:exclude-end -->

## Usage

Add the card to your dashboard using the Lovelace UI editor or YAML:

```yaml
type: custom:ha-card-anchor
anchor: nas
```

Open the dashboard with `#anchor_nas` appended to the URL to scroll to this marker.

**More-info after scroll:** Use the anchor-prefixed query params (Home Assistant does not handle these; this card does after the anchor is aligned):

- `anchor-more-info-entity-id` — entity to open in more-info (same idea as core `more-info-entity-id`)
- `anchor-more-info-view` — optional; same idea as core `more-info-view` (e.g. `history` for the History tab, `info` for the default)

Example (scroll to anchor, then open more-info on **History**):  
`?anchor-more-info-entity-id=script.reset_lights&anchor-more-info-view=history#anchor_lights`

The card dispatches `hass-more-info` on `<home-assistant>` (same listener as the rest of the UI; see `more-info-mixin` in the Home Assistant frontend).

**Do not use** core `more-info-entity-id` (or `more-info-view`) together with an anchor hash: the frontend opens that dialog immediately while this card defers scrolling until cards settle, so the behaviors clash. Use the `anchor-*` params above instead.

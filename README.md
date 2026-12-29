# An Post Parcel Tracker

<!-- ha-marketplace:exclude-start -->
[![Release](https://img.shields.io/github/v/release/ha-parcel-integrations/ha-an-post.svg)](https://github.com/ha-parcel-integrations/ha-an-post/releases)
[![Downloads](https://img.shields.io/github/downloads/ha-parcel-integrations/ha-an-post/total.svg)](https://github.com/ha-parcel-integrations/ha-an-post/releases)
[![Marketplace](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://hacs.xyz)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<!-- ha-marketplace:exclude-end -->

> 📦 Part of [**ha-parcel-integrations**](https://ha-parcel-integrations.github.io/), a family of package-tracking integrations for Home Assistant that all publish the same parcel format, statuses and events, so they plug into cross-carrier automations and the optional [Parcel Aggregator](https://github.com/ha-parcel-integrations/ha-parcel-aggregator). Browse the other carriers on the website.
>
> 💬 Questions or feedback? Join the discussion on the [Home Assistant community](https://community.home-assistant.io/t/packages-postnl-dhl-nl-dpd-and-gls-parcel-integration/112433/).

> ⚠️ **Not everything is confirmed yet.** Signing in and reading the parcel list work, but no *populated* parcel has been tracked with this integration yet, so the parcel details are not confirmed. Unknown statuses log a one-shot `WARNING` with a link to report them — see [Troubleshooting](#troubleshooting). If you get a real An Post parcel, a diagnostics dump after it updates is the single most useful thing you can contribute.

A custom Home Assistant integration that tracks your [An Post](https://www.anpost.com) parcels. Sign in with your own An Post account (the same one you use on [anpost.com](https://www.anpost.com) or the *An Post: Track & Manage* app) and every parcel it already knows about is imported automatically; a parcel someone else sent you can be added to the account's watchlist from Home Assistant too.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Options](#options)
- [Dynamic polling](#dynamic-polling)
- [Removal](#removal)
- [Sensors](#sensors)
- [Parcel status reference](#parcel-status-reference)
- [Events](#events)
- [Services](#services)
- [Examples](#examples)
- [Debugging](#debugging)
- [Troubleshooting](#troubleshooting)
- [Related integrations](#related-integrations)
- [Disclaimer](#disclaimer)
- [Contributing](#contributing)
- [License](#license)

## Features

- Auto-imports every parcel your An Post account already knows about — no per-parcel setup
- `an_post.track_parcel` / `an_post.untrack_parcel` services add or remove a bare tracking number from the account's own watchlist, for parcels the account has not linked yet
- Per-parcel sensor with the canonical status (`registered` / `in_transit` / `delivered` / `returning` / `problem` / …), An Post's own category id, the expected delivery moment and a tracking deep-link
- Summary sensors: incoming parcels, next delivery, en route to pickup point, awaiting pickup, recently delivered parcels
- Read-only **Deliveries** calendar with the expected delivery moments
- A `contents` note per parcel (`an_post.update_contents`) that titles the calendar event and shows on the next-delivery sensor
- Events + device triggers for no-code automations (parcel registered, status changed, delivered, delivery time changed)
- Automatic re-authentication when the An Post session expires
- Manual refresh button and a diagnostic last-update sensor

## Requirements

- An [An Post](https://www.anpost.com) account (the same login as the website or the *Track & Manage* app)

<!-- ha-marketplace:exclude-start -->
## Installation

### Marketplace (recommended)

1. Open the Marketplace and search for **An Post**.
2. Install it and restart Home Assistant if it asks you to.

Or click the button below to open it directly in the Marketplace:

[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ha-parcel-integrations&repository=ha-an-post&category=integration)

### Manual

Copy `custom_components/an_post` into your `config/custom_components/` folder and restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=an_post)

Or set it up by hand: add the integration via **Settings → Devices & Services → Add Integration → An Post**, then enter your An Post account's e-mail address and password. The integration signs in through the same identity service the app and website use and imports every parcel already on the account.

To add a parcel the account has not linked yet, use the [`an_post.track_parcel`](#services) service (or a [dashboard button](examples/dashboards/add_parcel_card.yaml)) — it is added to the account's own watchlist, so it also shows up if you open the An Post app.

## Options

Open **Configure** on the integration entry:

| Section | Option | Default | Description |
|---|---|---|---|
| Delivered parcels | Filter by / amount | last 7 days | How long delivered parcels stay visible on the delivered sensor. |

Changing an option reloads the integration; there is no restart needed.

## Dynamic polling

Polling isn't a setting here — instead of checking An Post at the same rate
around the clock, the integration adjusts its own cadence to what your parcels
are actually doing:

- **Quiet hours** — no polling between 00:00–06:00 local time, aside from one
  catch-up check at each end of that window (around midnight and around 6
  AM), so an overnight update is never missed.
- **Hot (every 15 minutes)** — while any tracked parcel is out for delivery
  today, starting an hour before its delivery window opens (or immediately if
  no window is known yet).
- **Normal (every 45 minutes)** otherwise — this is also the minimum cadence,
  since it's the only way to discover a new shipment that appears on the
  account without going through Home Assistant. Delivered parcels never
  affect the cadence — only what's still in transit counts.
- A small, fixed per-install offset is added on top, so not every An Post
  installation out there polls at exactly the same second.

An Post's current status vocabulary has no same-day-delivery category, so the
hot tier does not trigger in practice today — the logic is in place and will
kick in automatically if that ever changes.

Installs that were still on a fixed interval move over automatically —
nothing to change. This is now the polling behaviour across the
parcel-integrations suite, where the cadence is no longer a setting anywhere.

## Removal

Standard HA removal applies: **Settings → Devices & Services → An Post → ⋮ → Delete**. Nothing extra is required on An Post's side — the integration only reads the account.

## Sensors

The integration creates one device per An Post account, named **`An Post account`**. With several accounts, rename the devices to tell them apart. Entities created before 1.0.2 keep their old entity IDs.

| Friendly name pattern | Description |
|---|---|
| `An Post account Incoming parcels` | Number of active tracked parcels, full list under the `parcels` attribute |
| `An Post account Parcel <barcode>` | One per tracked parcel; state is the canonical status, attributes carry the full normalised parcel |
| `An Post account Next delivery` | Earliest expected delivery moment across all active parcels |
| `An Post account En route to pickup point` | Active parcels heading to a pickup point or locker, full list under `parcels` |
| `An Post account Awaiting pickup` | Parcels ready to collect at a pickup point (reads 0 until An Post reports that status) |
| `An Post account Delivered parcels` | Recently delivered parcels (see the retention option) |
| `An Post account Deliveries` | Read-only calendar of expected deliveries, no extra API calls |
| `An Post account Last successful update` | Diagnostic: when An Post was last polled successfully |

A delivered parcel moves from its per-parcel sensor to the delivered sensor automatically.

An **`An Post account Deliveries`** calendar entity is also created, showing
expected delivery dates for active parcels — read-only, no extra API calls.

An **`An Post account Refresh`** button entity forces an immediate poll,
without waiting for the next scheduled interval.

Every parcel exposed on a sensor attribute uses a carrier-agnostic shape:

| Key | Type | Meaning |
|---|---|---|
| `carrier` | string | `"An Post"` |
| `barcode` | string | Parcel tracking number |
| `sender` | string \| null | Retailer name, when known |
| `receiver` | string \| null | Recipient name |
| `contents` | string \| null | What is in the parcel, as set with `an_post.update_contents` or the `contents` field on `an_post.track_parcel` (kept on this machine only) |
| `status` | `ParcelStatus` | Canonical status — see the [status reference](#parcel-status-reference) |
| `raw_status` | string \| null | An Post's own numeric tracking-event category (power users) |
| `delivered` | bool | Whether the parcel has been delivered |
| `delivered_at` | ISO 8601 \| null | Delivery moment, if known |
| `planned_from` | ISO 8601 \| null | Expected delivery moment, in Irish time. Empty once the parcel is delivered or returning. |
| `planned_to` | ISO 8601 \| null | End of that same Irish day (23:59:59), because An Post gives one moment, not a window. Empty when `planned_from` is. |
| `pickup` | bool | `true` when the parcel has a locker PIN (or has reached a pickup point). |
| `pickup_point` | string \| null | Always `null` for now — the payload carries no pickup-point name. |
| `url` | string \| null | Deep link to the parcel's tracking page on anpost.com |
| `weight` | float \| null | Always `null` — An Post does not expose parcel weight. |
| `dimensions` | dict \| null | Always `null` — An Post does not expose parcel dimensions. |
| `history` | list \| null | Always `null` for now — the per-event timeline lives on a detail endpoint whose response shape has not yet been confirmed live. |
| `raw` | dict | The original An Post API payload |

## Parcel status reference

The `status` field is the carrier-agnostic enum shared by the whole integration family. An Post's own tracking-event category maps onto it as follows:

| `status` | Meaning | An Post category |
|---|---|---|
| `registered` | Item received into the network, or info received electronically ahead of the physical scan | `Item received`, `Info received` |
| `in_transit` | Moving through the network, including customs clearance | `In transit`, `Sorting`, `Customs` |
| `out_for_delivery` | *(never produced — An Post's own vocabulary has no same-day-delivery category)* | — |
| `at_pickup_point` | *(not produced yet — no "ready for collection" category has been seen)* | — |
| `delivered` | Delivered | `Delivered` |
| `returning` | Going back to the sender | `Return to sender` |
| `problem` | An Post reports a delivery attempt or other exception | `Delivery attempted` |
| `unknown` | Not yet scanned (a watchlisted-but-unseen parcel), or a category we have not mapped yet | — |

An Post's own numeric category is always available as `raw_status`.

## Events

The integration fires these on the event bus (also available as device triggers on the An Post device):

| Event | When |
|---|---|
| `an_post_parcel_registered` | A new parcel appears in the active list |
| `an_post_parcel_status_changed` | A parcel's canonical status changes (`old_status` / `new_status` in the payload), except the final hop to delivered |
| `an_post_parcel_delivered` | A parcel is delivered |
| `an_post_parcel_delivery_time_changed` | The expected delivery moment changes |

Every payload is the full normalised parcel plus the account's `device_id`. Events are suppressed on the first refresh after start-up.

## Services

| Service | Fields | Description |
|---|---|---|
| `an_post.track_parcel` | `config_entry_id`, `tracking_code`, `contents` (optional) | Add a bare tracking number to the chosen account's own watchlist, optionally noting what is in it |
| `an_post.untrack_parcel` | `config_entry_id`, `tracking_code` | Remove a tracking number from the watchlist |
| `an_post.update_contents` | `tracking_code`, `contents`, `config_entry_id` (optional) | Set what is in a parcel, tracked or not; an empty `contents` clears it. It goes to every account that lists the code; name one with `config_entry_id` (needed for a code none lists yet). |

These call An Post's own server-side watchlist, not local storage — the parcel is folded into the account's regular inbox by An Post itself, so it also appears if you open the *Track & Manage* app. `config_entry_id` picks which configured account to change when you have more than one.

The `contents` text you set is stored locally, titles the parcel's calendar event and shows on the next-delivery sensor.

## Examples

Ready-to-paste automations and a dashboard snippet live in [`examples/`](examples/), including adding a parcel to the watchlist from a Lovelace card.

### Community Lovelace cards

Third-party cards that work with this integration's sensors:

- [jonisnet/ha-parcel-card](https://github.com/jonisnet/ha-parcel-card)
- [klaptafel/ha-package-tracker-card](https://github.com/klaptafel/ha-package-tracker-card)

## Debugging

```yaml
logger:
  logs:
    custom_components.an_post: debug
```

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `invalid_auth` error during setup | Wrong e-mail or password |
| `cannot_connect` error during setup | An Post's identity service or `my-deliveries-api` is unreachable; check your network |
| A parcel shows `unknown` | An Post has not scanned it yet (typical right after adding it to the watchlist), or the tracking-event category is one we have not mapped |
| A status logs "Unrecognised An Post tracking-event category" | Please [open an issue](https://github.com/ha-parcel-integrations/ha-an-post/issues/new?template=unrecognised_status.yml) with the logged line so the mapping can be extended |
| Reauth notification appears | The stored session expired or the password changed on An Post's side — sign in again on the notification |

## Related integrations

This integration is part of [**ha-parcel-integrations**](https://ha-parcel-integrations.github.io/) — a family of
parcel-carrier integrations that all publish the same canonical parcel format,
statuses and events.

- [**Parcel Aggregator**](https://github.com/ha-parcel-integrations/ha-parcel-aggregator) rolls every installed carrier
  up into one set of sensors.
- Browse [the organisation](https://ha-parcel-integrations.github.io/) for the current list of supported carriers.

## Disclaimer

This is an independent, community-built project. It is not affiliated with, endorsed by, sponsored by, or supported by An Post, Home Assistant, or any other third party referenced in this project. Please don't contact An Post for support with this integration.

All third-party trademarks, trade names, product names, logos, and other brand assets are the property of their respective owners. References to them are solely to identify the relevant carrier or service and do not imply affiliation, sponsorship, or endorsement. Nothing in this project grants or implies any licence or right to use third-party brand assets.

This integration may rely on public, unofficial, or undocumented carrier interfaces, accessed with your own account or API key where required. These may change or be withdrawn without notice and may be subject to An Post's terms. Data is sent only to An Post's own services or those of its group; this project operates no servers of its own. You are responsible for ensuring that your use complies with applicable law and those terms. Use is at your own risk; see the [licence](LICENSE) for warranty limitations.

## Contributing

Pull requests and issues are welcome. Please open an issue before
submitting a large change.

## License

[MIT](LICENSE)

# Changelog

## 0.25.2 - International door accessorials

- `international_quote`: new `pickup_services` and `delivery_services`
  (liftgate, residential, appointment, limited access, inside, driver assist),
  validated like the domestic tools and sent as `pickupInfo.serviceOptions` /
  `deliveryInfo.serviceOptions`. Before this, a home or no-dock door delivery
  was quoted, and then booked, without them (about $285 short on a sample air
  import).

## 0.25.0 - Duties and customs codes

- `international_duty_estimate`: estimated US import duty in dollars per
  commodity line (10-digit HTS code, country of origin, declared value), ocean
  or air, from current tariff rates including Section 301 / 232 measures. An
  estimate, not a ruling; excludes MPF, HMF and broker fees. Pairs with
  `international_quote` for a landed cost. Auth required, capped per account
  per day.
- `hs_code_search`: HTS (import) or Schedule B (export, origin US) codes by
  product keywords or code prefix. Free, no account needed.

## 0.24.0 - International booking parity

- `international_quote`: cargo can be ocean containers (20'DV, 40'DV, 40'HC)
  or total volume as well as pallets. Options show the containers quoted, the
  border crossing and leg schedule on US / Mexico truck routes, and services a
  route does not include.
- `international_book`: typed `customs` (hazmat confirmation, tax ids,
  importer / exporter of record, Schedule B / HTS / HS commodity lines, EEI
  authorization or ITN, importer registration numbers, ISF parties). Stops
  take street2, state, driver instructions and a required time window, as gw
  requires. Items can be omitted for container or volume quotes.
- `international_customs`: the same typed `customs` fields.
- Server instructions cover the international checklist and customs rules by
  lane.
- `parcel_book`, `multistop_book` and `compare_freight_costs` no longer
  advertise `$ref` in their input schemas (a reused schema made the second
  stop a reference some clients cannot read). The e2e check now covers every
  tool.

## 0.23.1

- `international_quote`: transit days were always 0. gw's `transitTime` is in
  seconds, not milliseconds.
- `international_settings`: reads the country list from `list_data`, so the
  supported-country count and per-country rules come back.

## 0.23.0 - International (Air / Ocean)

- `international_quote`: air and ocean rates for lanes with at least one end
  outside the US / Canada (`POST /api/v1/international/quote`). Options come
  back cheapest first with mode, service, door service, transit days, ports
  and validity. Sends progress notifications while the forwarder prices.
- `international_book`: books the chosen option
  (`POST /api/v1/international/book`), with `port_charges_acknowledged` for
  door-to-port and port-to-door options. A slow booking is reported as unknown
  and is not retried, since international bookings cannot be cancelled.
- `international_customs`: read or merge customs data on a booked order.
- `international_settings`: account enablement and per-country rules.
- Server instructions and the workflow rules name `international_book` as a
  booking tool that needs explicit user confirmation.
- server.json version realigned with package.json.

## 0.22.0 — FedEx parcel

- `parcel_quote`: FedEx rates for small packages on US lanes through Warp's
  Freight API (`POST /api/v1/parcel/options`). Returns every option, each
  service level once per pickup type (`fedex_pickup` / `dropoff`). Requires a
  signed-in account.
- `parcel_book`: books the chosen option (`POST /api/v1/parcel/book`) with the
  same "pending is not failed" handling as `book`. Parcel quote ids book only
  through `parcel_book`.
- Server instructions and the workflow rules name `parcel_book` as a booking
  tool that needs explicit user confirmation.
- e2e tool list now includes `price_check`, which was missing.

## 0.19.3 — Security

Security fixes (reported by Syed Anas Mohiuddin, maintainer of mcp-safeguard):

- Enforce the perishable/reefer commodity policy (`checkCommodity`) across all
  commodity-accepting quote tools (`van_quote`, `box_truck_quote`, `ftl_quote`,
  `ltl_quote`, `ltl_market_options`, and per-lane in `batch_quote`), not just
  `compare_modes` and `multistop_quote`.
- Add 5-digit ZIP validation and the US-domestic (`isCanadianPostal`) guard to
  `book` and `batch_book` address handling, matching the quote tools.
- Verify each `multistop_book` leg's ZIP against the quoted stop sequence.
- HTML-escape city/state (`cityState`) in the bookings confirmation card widget.

Also added `SECURITY.md` and enabled GitHub private vulnerability reporting.

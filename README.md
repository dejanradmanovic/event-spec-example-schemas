# event-spec-example-schemas

An example tracking plan for [event-spec](https://github.com/dejanradmanovic/event-spec): the
event specs, sources and destinations of a small online shop, kept in their own repository the
way an analytics team would keep them.

The event-spec example projects (one per SDK) pull their specs from here, so this repository
is also how event-spec is tested end to end. It is an example, not part of event-spec: copy
whatever is useful for your own plan.

## Layout

```
event-spec.yaml             workspace: name, registry mode, directories
specs/<namespace>/<event>/<version>.yaml
sources/<source>.yaml       one per example app: language, events, output path
destinations/<name>.yaml    Amplitude, the event-spec relay, a generic HTTP collector, PostHog, Mixpanel, Segment, RudderStack, GA4, noop
.github/workflows/          validation, breaking-change checks, codegen, catalog, release
SCENARIOS.md                what every example project tests, with a stable ID per scenario
```

The plan covers each kind of spec:

| What | Where |
|---|---|
| Every event type | `track` for most events; `identify` (`users/user_identified`), `alias` (`users/user_aliased`), `group` (`accounts/account_grouped`), `page` (`navigation/page_viewed`) |
| Every property type | `string`, `number`, `integer`, `boolean`, `array` and `object` (`ecommerce/checkout_completed`) |
| Property constraints | `enum`, `pattern`, `minimum`, `maximum`, `default` and `aliases` |
| Every status | `draft` (`checkout_started`), `active`, `deprecated` (`order_refunded`, and old versions), `deleted` (`wishlist_shared`) |
| Versions | `product_viewed` 1-0-0 → 1-1-0 (a new optional property), `checkout_completed` 1-0-0 → 2-0-0 (breaking: `total` becomes `total_cents`) |
| Sampling | `random` (`search_performed` at 25%, `checkout_completed` at 100%), `user_id_hash` (`experiment_exposed` at 50%) |
| Destinations | `user_logged_out` 1-0-1 goes to Amplitude only; other events go to every destination |
| Generic HTTP | `collector` sends to an internal collector with the generic HTTP provider: `track` to a custom path, the other operations to the default ones, with an OAuth 2.0 token. No source sends to it yet: a source that lists it needs a generic HTTP provider in its app |
| PostHog | `posthog` sends to PostHog Cloud's EU region with the PostHog provider, with `group` calls identifying the `company` group type. No source sends to it yet: a source that lists it needs a PostHog provider in its app |
| Mixpanel | `mixpanel` sends to Mixpanel's EU region with the Mixpanel provider, with `group` calls identifying the `company` group key. No source sends to it yet: a source that lists it needs a Mixpanel provider in its app |
| Segment | `segment` sends to a Segment source in Segment's US region with the Segment provider. No source sends to it yet: a source that lists it needs a Segment provider in its app |
| RudderStack | `rudderstack` sends to a RudderStack source through the workspace's data plane with the RudderStack provider. No source sends to it yet: a source that lists it needs a RudderStack provider in its app |
| GA4 | `ga4` sends to a Google Analytics 4 web data stream through the Measurement Protocol with the GA4 provider. No source sends to it yet: a source that lists it needs a GA4 provider in its app, and its events need names GA4 accepts, through `provider_overrides.ga4` where the spec's don't |
| Context properties | `product_list_viewed` 1-1-0 attaches only, and requires, `anonymous_id` and `session_id` |
| Property priority | `checkout_completed` 2-0-1 merges its `shipping_address` with the context attribute of the same name (`merge`); other events keep the event's value |
| Version pinning | `web-app` pins `ecommerce/product_viewed` to 1-0-0 |
| Provider overrides | The latest version of each `track` event GA4 can take renames it for GA4 alone (`provider_overrides.ga4`), to GA4's recommended events where there is one: `login`, `sign_up`, `begin_checkout`, `add_to_cart` (`product_id` → `item_id`), `view_item_list` (`list_id` → `item_list_id`), `view_item` (`product_id`, `product_name`, `category` and `variant` → `item_*`) and `search`, and `experiment_exposed`. `checkout_completed` has none: its `shipping_address` object is a parameter GA4 can't take |
| Secrets | destinations read keys from `${ENV_VAR}` references, never from the files |

## Using these specs in a project

In git registry mode, a project points its own `event-spec.yaml` at this repository:

```yaml
version: 1
workspace: example-shop
registry:
  mode: git
  remote: https://github.com/dejanradmanovic/event-spec-example-schemas.git
  branch: main   # or pin the whole plan to a release: ref: v1.0.0
```

Then:

```bash
event-spec pull                # clone or update the specs into the local cache
event-spec generate go-api     # typed wrappers for one source, at its output path
event-spec generate            # or every source in the workspace
event-spec audit go-api        # how much of the plan the code uses
```

- **Pin a single event:** use `version_pinning` in the source.
- **Pin the whole plan:** set `registry.ref` to a release tag.

The sources here are named after the example projects (`go-api`, `web-app`, `kotlin-server`,
`ios-app`, `python-api`), and their output paths are the paths inside those projects.

## Changing the plan

```bash
event-spec new ecommerce/coupon_applied --type track --owner growth-team \
  --description "Fired when a coupon is applied to the cart."
event-spec validate
```

A published version file doesn't change in a breaking way. To change an event:

1. Copy its latest version file to the next SchemaVer: patch for wording, minor for additions
   that don't break consumers, major for anything that does.
2. Make the change, and check the bump:
   ```bash
   event-spec diff ecommerce/product_viewed 1-0-0 1-1-0
   ```
3. Set the old version's `status` to `deprecated` once consumers have moved, and to `deleted`
   when it must no longer be sent. Don't remove the file: sources can pin it.

## CI

| Workflow | When | What |
|---|---|---|
| `specs.yml` | every push and pull request | the [`validate` action](https://github.com/dejanradmanovic/event-spec/tree/main/validate), then the [`generate` action](https://github.com/dejanradmanovic/event-spec/tree/main/generate), which generates every source without committing anything. `validate` checks every spec, and compares every changed version file with the base branch. It comments on the pull request and fails on a wrong version bump or a breaking edit to a published version. A breaking change behind a correct major bump needs the `breaking-change` label. A second job starts a registry server from [event-spec-example-infra](https://github.com/dejanradmanovic/event-spec-example-infra) with the plan as it was before the change, writes a `publish --dry-run` of the checkout to the job summary, then publishes every spec in the checkout |
| `catalog.yml` | push to `main` | `event-spec docs`, published to GitHub Pages, with the CLI from the [`setup` action](https://github.com/dejanradmanovic/event-spec/tree/main/setup) |
| `release.yml` | manual | tags `v{version}` and creates a GitHub Release |

`validate` runs with `--strict`. The plan keeps deprecated and deleted versions on purpose,
which strict mode allows, and `web-app` stays pinned to a deprecated version to show a
gradual migration, which only prints a note. Strict mode fails if a source pins a deleted
version.

The workflows pin the event-spec actions to a release tag, and the actions install the
latest CLI. Dependabot opens a pull request when a new release of the actions comes out.

## Running the checks locally

With the [event-spec CLI](https://github.com/dejanradmanovic/event-spec/releases) installed:

```bash
event-spec validate
event-spec diff specs/ecommerce/checkout_completed/1-0-0.yaml specs/ecommerce/checkout_completed/2-0-0.yaml  # compare two versions
event-spec generate   # every source, each at its output path (ignored by git here)
event-spec docs --out site
```

# Scenarios

What every event-spec example project exercises. The five SDK examples (Go, TypeScript,
Kotlin, Swift and Python) cover the same scenarios against the same specs, so their results
can be compared, and a gap shows up as an empty cell.

Each scenario has a stable ID, such as `HOOK-OTEL-03`. Tests, workflows and issues cite it by
that ID. An ID is never reused or renumbered: a scenario that no longer applies is marked
**Retired** and keeps its row.

## Reading the matrix

There is a column for each SDK and for each provider an example sends to: Amplitude, the
event-spec relay (the registry server's `/v1` endpoints), Noop, Generic HTTP (the
`collector` destination), PostHog (the `posthog` destination), Mixpanel (the `mixpanel` destination),
Segment (the `segment` destination), RudderStack (the `rudderstack` destination) and GA4 (the `ga4`
destination). A cell says how
the scenario is covered:

| Cell | Meaning |
|---|---|
| _(empty)_ | Not covered yet |
| a link | Covered: the test or workflow that checks it |
| `n/a` | Doesn't apply, with a footnote saying why |

The CLI and Distribution scenarios are covered once per example, in its CI workflow. A
provider column is filled in only when the scenario depends on the provider.

## Operations

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `OP-TRACK-TYPED` | `track` through a generated wrapper | | | | | | | | | | | | | | |
| `OP-TRACK-UNTYPED` | `track` through the untyped client | | | | | | | | | | | | | | |
| `OP-IDENTIFY-TYPED` | `identify` through a generated wrapper | | | | | | | | | | | | | | |
| `OP-IDENTIFY-UNTYPED` | `identify` through the untyped client | | | | | | | | | | | | | | |
| `OP-GROUP-TYPED` | `group` through a generated wrapper | | | | | | | | | | | | | | |
| `OP-GROUP-UNTYPED` | `group` through the untyped client | | | | | | | | | | | | | | |
| `OP-PAGE-TYPED` | `page` through a generated wrapper | | | | | | | | | | | | | | |
| `OP-PAGE-UNTYPED` | `page` through the untyped client | | | | | | | | | | | | | | |
| `OP-ALIAS-TYPED` | `alias` through a generated wrapper | | | | | | | | | | | | | | |
| `OP-ALIAS-UNTYPED` | `alias` through the untyped client | | | | | | | | | | | | | | |

## Context

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `CTX-01` | Global context reaches every event | | | | | | | | | | | | | | |
| `CTX-02` | Transaction or middleware context reaches the events inside it | | | | | | | | | | | | | | |
| `CTX-03` | Client context reaches the client's events | | | | | | | | | | | | | | |
| `CTX-04` | A per-call override reaches that event | | | | | | | | | | | | | | |
| `CTX-05` | Precedence: per-call over client over transaction over global | | | | | | | | | | | | | | |
| `CTX-06` | `identify` with an ambient user from the context | | | | | | | | | | | | | | |
| `CTX-07` | `identify` with no ambient user | | | | | | | | | | | | | | |
| `CTX-08` | `context_properties` attaches only the listed attributes (`product_list_viewed`) | | | | | | | | | | | | | | |
| `CTX-09` | A listed context property missing from the context is a validation violation (`product_list_viewed` without `session_id`) | | | | | | | | | | | | | | |
| `CTX-10` | `property_priority: merge` merges a property with the context attribute of the same name, the event winning (`checkout_completed` `shipping_address`) | | | | | | | | | | | | | | |
| `CTX-11` | With no `property_priority`, a property keeps the event's value over a context attribute of the same name | | | | | | | | | | | | | | |

## Destinations

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `DEST-01` | An event with `destinations` reaches only those providers (`user_logged_out` → Amplitude) | | | | | | | | | | | | | | |
| `DEST-02` | An event without `destinations` reaches every provider | | | | | | | | | | | | | | |
| `DEST-03` | A call's own destinations replace the spec's | | | | | | | | | | | | | | |

## Generic HTTP

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `GHTTP-01` | Each operation goes to its own endpoint: `track` to the `collector` destination's `/v1/events`, the others to their defaults | | | | | | | | | | | | | | |
| `GHTTP-02` | A flush with several operations queued sends one request per operation, each holding only its own events | | | | | | | | | | | | | | |
| `GHTTP-03` | The OAuth 2.0 access token is fetched once and reused until shortly before it expires | | | | | | | | | | | | | | |
| `GHTTP-04` | A 401 from the collector refreshes the token and sends the request once more | | | | | | | | | | | | | | |

## PostHog

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `PH-01` | Each operation becomes its PostHog event: `track` under its own name, `identify` as `$identify`, `group` as `$groupidentify` for the destination's `company` group type, `page` as `$pageview`, `alias` as `$create_alias` | | | | | | | | | | | | | | |
| `PH-02` | The call's context reaches PostHog as its standard properties (`$app_version`, `$os_name`, `$locale`, …), and a property the event sets keeps its value | | | | | | | | | | | | | | |
| `PH-03` | An event PostHog asks to retry is sent again with the same UUID; an event it drops is reported | | | | | | | | | | | | | | |
| `PH-04` | A call PostHog would drop, such as `identify` without a user ID, fails when it is made, and nothing is queued | | | | | | | | | | | | | | |

## Mixpanel

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `MX-01` | Each supported operation reaches its Mixpanel API: `track` as an event through `/track` (or `/import` with the import API), `identify` as a `$set` on the user's profile, `group` as a `$set` on the `company` group's profile and, with a user ID, a `$union` that adds the group to the user's profile | | | | | | | | | | | | | | |
| `MX-02` | `page` and `alias` fail with the unsupported-operation error, and nothing is sent | | | | | | | | | | | | | | |
| `MX-03` | An event carries `$user_id` and `$device_id` for simplified ID merge, and the call's context as Mixpanel's default properties (`$app_version_string`, `$os`, …); a property the event sets keeps its value | | | | | | | | | | | | | | |
| `MX-04` | A message ID Mixpanel won't take as `$insert_id` becomes the same derived UUID on every retry; with the import API, events Mixpanel rejects in a batch are reported, and the rest are stored | | | | | | | | | | | | | | |
| `MX-05` | With the default track API, requests carry the token in the body and no `Authorization` header, as form posts a browser sends without a CORS preflight; a service account switches to the import API | | | | | | | | | | | | | | |

## Segment

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `SG-01` | Each operation becomes the Segment Spec message of the same name, in a `/v1/batch` request with `sentAt`: `track` with `event` and `properties`, `identify` with `traits`, `group` with `groupId` and `traits`, `page` with `name` and `properties`, `alias` with `previousId` | | | | | | | | | | | | | | |
| `SG-02` | The call's context reaches Segment's `context` object under Segment's names (`app`, `device`, `os`, `locale`, `userAgent`, `ip`, …), and other context attributes keep their own names | | | | | | | | | | | | | | |
| `SG-03` | Requests carry the write key as `Authorization: Basic`, and a batch is split so that no request is larger than 500 KB | | | | | | | | | | | | | | |
| `SG-04` | A call Segment would reject fails when it is made, and nothing is queued: one without a user ID or an anonymous ID, a `group` without a group ID, an `alias` without a previous ID, or a message larger than 32 KB | | | | | | | | | | | | | | |

## RudderStack

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `RS-01` | Each operation becomes the message of the same name, in a `/v1/batch` request to the configured data plane: `track` with `event` and `properties`, `identify` with `traits`, `group` with `groupId` and `traits`, `page` with `name` and `properties`, `alias` with `previousId` | | | | | | | | | | | | | | |
| `RS-02` | Every message carries `channel` (`server` by default), the call's time as `originalTimestamp` and the send time as `sentAt`, and no `timestamp`, so RudderStack corrects for the sender's clock | | | | | | | | | | | | | | |
| `RS-03` | Requests carry the write key as `Authorization: Basic`, and a batch is split so that no request is larger than 500 KB (512,000 bytes) | | | | | | | | | | | | | | |
| `RS-04` | A call RudderStack would reject fails when it is made, and nothing is queued: one without a user ID or an anonymous ID, a `group` without a group ID, an `alias` without a previous ID, or a message larger than 32 KB | | | | | | | | | | | | | | |

## GA4

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `GA4-01` | `track` becomes a GA4 event of the same name with its properties as parameters, and `page` a `page_view` event with `page_location`, `page_referrer` and `page_title`, in requests to `/mp/collect` with the stream's `measurement_id` and `api_secret` | | | | | | | | | | | | | | |
| `GA4-02` | `identify` sends nothing at once: its traits ride as `user_properties` on that user's later events, and not on earlier ones; with `identify_user_properties: false`, and always for `group` and `alias`, the call fails as unsupported | | | | | | | | | | | | | | |
| `GA4-03` | A flush sends each user's events together, in requests of up to 25 events under 130 kB | | | | | | | | | | | | | | |
| `GA4-04` | A call GA4 would drop fails when it is made, and nothing is queued: a name that is too long, has characters other than letters, digits and `_`, or is reserved; an object or array parameter other than `items`; more than 25 parameters; or no anonymous ID | | | | | | | | | | | | | | |
| `GA4-05` | A `provider_overrides.ga4` entry renames the event and its properties for GA4 only: `product_viewed` 1-2-0 is sent as `view_item` with `item_id`, `item_name`, `item_category` and `item_variant`, while other destinations get `Product Viewed` and the spec's names | | | | | | | | | | | | | | |

## Spec lifecycle

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `LIFE-01` | A `draft` event is dropped by default (`checkout_started`) | | | | | | | | | | | | | | |
| `LIFE-02` | A `draft` event is sent when drafts are allowed | | | | | | | | | | | | | | |
| `LIFE-03` | A `deprecated` event warns and is sent (`order_refunded`) | | | | | | | | | | | | | | |
| `LIFE-04` | A `deleted` event is rejected (`wishlist_shared`) | | | | | | | | | | | | | | |
| `LIFE-05` | A SchemaVer bump regenerates the wrappers (`product_viewed` 1-0-0 → 1-1-0) | | | | | | | | | | | | | | |
| `LIFE-06` | A source's version pinning selects the pinned version | | | | | | | | | | | | | | |

## Hooks: validation

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `HOOK-VAL-01` | An invalid payload is rejected (wrong type, missing required property, enum, pattern, minimum or maximum) | | | | | | | | | | | | | | |
| `HOOK-VAL-02` | With `hooks.validation.mode: warn`, an invalid payload is logged and sent (no spec sets it yet) | | | | | | | | | | | | | | |
| `HOOK-VAL-03` | The hook reads each event's schema from the spec, with no hand-written schemas | | | | | | | | | | | | | | |

## Hooks: sampling

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `HOOK-SAMP-01` | `random` keeps about the spec's rate (`search_performed` at 25%) | | | | | | | | | | | | | | |
| `HOOK-SAMP-02` | `user_id_hash` keeps the same users on every call (`experiment_exposed` at 50%) | | | | | | | | | | | | | | |
| `HOOK-SAMP-03` | The hook reads each event's `hooks.sampling` from the spec, with no hand-written policy | | | | | | | | | | | | | | |

## Hooks: logging

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `HOOK-LOG-01` | Each call logs the expected structured fields | | | | | | | | | | | | | | |
| `HOOK-LOG-02` | A failed or dropped event logs its outcome | | | | | | | | | | | | | | |

## Hooks: OpenTelemetry

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `HOOK-OTEL-01` | A span per call, a child of the current span | | | | | | | | | | | | | | |
| `HOOK-OTEL-02` | A child span per provider | | | | | | | | | | | | | | |
| `HOOK-OTEL-03` | Outcomes: delivered, failed, and dropped (by sampling or validation) recorded as dropped, not as an error | | | | | | | | | | | | | | |
| `HOOK-OTEL-04` | `user.id` is recorded only when opted in | | | | | | | | | | | | | | |
| `HOOK-OTEL-05` | Provider requests carry the W3C trace context | | | | | | | | | | | | | | |

## Hooks: custom

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `HOOK-CUSTOM-01` | A custom hook runs at each stage (before, after, error, finally) | | | | | | | | | | | | | | |
| `HOOK-CUSTOM-02` | A custom hook uses the context or scope stages | | | | | | | | | | | | | | |
| `HOOK-CUSTOM-03` | A custom hook changes an event, and drops one | | | | | | | | | | | | | | |

## Delivery and failure

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `DLV-01` | Retries with backoff on 5xx | | | | | | | | | | | | | | |
| `DLV-02` | Retries with backoff on 429, honouring `Retry-After` | | | | | | | | | | | | | | |
| `DLV-03` | Rate limiting | | | | | | | | | | | | | | |
| `DLV-04` | Queue overflow policy | | | | | | | | | | | | | | |
| `DLV-05` | One provider fails while the others succeed | | | | | | | | | | | | | | |
| `DLV-06` | Flush sends what is queued | | | | | | | | | | | | | | |
| `DLV-07` | Shutdown on exit sends what is queued, then stops | | | | | | | | | | | | | | |
| `DLV-08` | Noop mode sends nothing and reports success | | | | | | | | | | | | | | |

## CLI

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `CLI-NEW` | `new` scaffolds a spec that `validate` accepts | | | | | | | | | | | | | | |
| `CLI-VALIDATE` | `validate`, and `validate --strict` | | | | | | | | | | | | | | |
| `CLI-DIFF-BREAKING` | `diff` reports a breaking change (`checkout_completed` 1-0-0 → 2-0-0) | | | | | | | | | | | | | | |
| `CLI-DIFF-COMPATIBLE` | `diff` reports a non-breaking change (`product_viewed` 1-0-0 → 1-1-0) | | | | | | | | | | | | | | |
| `CLI-GENERATE` | `generate`, with a drift check that fails on stale generated code | | | | | | | | | | | | | | |
| `CLI-PULL` | `pull` fetches this repository into the local cache | | | | | | | | | | | | | | |
| `CLI-AUDIT` | `audit` reports coverage, and fails below the threshold | | | | | | | | | | | | | | |
| `CLI-DOCS` | `docs` builds the catalog | | | | | | | | | | | | | | |
| `CLI-SERVE` | `serve` runs the registry server and its relay | | | | | | | | | | | | | | |
| `CLI-PUBLISH` | `publish` sends specs to the registry server | | | | | | | | | | | | | | |
| `CLI-ADMIN` | `admin` manages sources, destinations and keys on the server | | | | | | | | | | | | | | |

## Distribution

| ID | Scenario | Go | TypeScript | Kotlin | Swift | Python | Amplitude | Relay | Noop | Generic HTTP | PostHog | Mixpanel | Segment | RudderStack | GA4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `DIST-01` | The SDK comes from its public registry (Go module proxy, npm or GitHub Packages, Maven Central, Swift Package Manager by tag, PyPI), never from a workspace path | | | | | | | | | | | | | | |
| `DIST-02` | The CLI comes from the release binaries | | | | | | | | | | | | | | |
| `DIST-03` | The CLI comes from the Docker image | | | | | | | | | | | | | | |

## Monorepo

These are covered once, by
[event-spec-example-fullstack](https://github.com/dejanradmanovic/event-spec-example-fullstack): a React
app and a Node API with their own specs in the same repository, in local registry mode. It
doesn't use the specs in this repository, so this table has one column instead of the SDKs and
providers.

| ID | Scenario | Full-stack example |
|---|---|---|
| `MONO-01` | One pull request holds a spec change, its regenerated wrappers and the code that uses them, and CI checks all three | [CI workflow](https://github.com/dejanradmanovic/event-spec-example-fullstack/blob/main/.github/workflows/ci.yml) |
| `MONO-02` | A breaking spec change fails the build of the app that sends the event, and only that app | [Demonstration pull request](https://github.com/dejanradmanovic/event-spec-example-fullstack/pull/1) |
| `MONO-03` | Two sources generate from one workspace into separate packages, each with only its own events | [Sources](https://github.com/dejanradmanovic/event-spec-example-fullstack/tree/main/sources), checked by the [Specs job](https://github.com/dejanradmanovic/event-spec-example-fullstack/blob/main/.github/workflows/ci.yml) |
| `MONO-04` | `audit` reports each app's coverage separately | [Specs job](https://github.com/dejanradmanovic/event-spec-example-fullstack/blob/main/.github/workflows/ci.yml) |
| `MONO-05` | Browser and server events from one person end up on the same user | [End-to-end test](https://github.com/dejanradmanovic/event-spec-example-fullstack/blob/main/e2e/analytics.spec.ts) |
| `MONO-06` | One trace covers the browser, the API and the API's request to the relay | [End-to-end test](https://github.com/dejanradmanovic/event-spec-example-fullstack/blob/main/e2e/analytics.spec.ts) |

## Adding a scenario

1. Add a row to the section it belongs to, with the next free number in that section (`HOOK-VAL-04`
   after `HOOK-VAL-03`). The CLI and Operations sections use names (`CLI-PULL`) instead of
   numbers.
2. Leave its cells empty, and open an issue for each example that needs to cover it.
3. If no spec in this repository exercises the scenario, add or change a spec in the same pull
   request, and name the spec in the scenario.

## Adding a column

For a new SDK or provider, add a column to every table except Monorepo, after the last SDK or the last
provider. Leave its cells empty, then fill them in from the new example's tests. Mark the
scenarios that can't apply as `n/a`, with a footnote.

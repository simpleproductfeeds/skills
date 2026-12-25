# Proven workflows + write etiquette

Recipes that work in real sessions, plus the etiquette that keeps writes
safe. Each maps to the tools named in SKILL.md's operating loop.

## The weekly audit

"Check all my feeds' health, group any errors by root cause, and tell me
the single highest-impact fix."
→ `spf_list_feeds` → `spf_feed_health` per feed → `spf_feed_findings`.
Findings arrive grouped by cause with affected counts — lead with the
config-level cause that collapses the most errors (one domain/mapping fix
often clears hundreds of per-row errors).

## Disapproval triage

"Google disapproved products. Separate config-level causes from per-product
ones, give me admin links for the manual fixes."
→ `spf_feed_findings` (severity: error) → for each category decide:
pattern (→ rule or mapping fix) vs per-product (→ overrides, or the
included Shopify admin links for source-data fixes like missing images).

## Title sweep (preview-first in action)

"Improve my titles following Google best practices."
→ `spf_feed_products` to sample current titles → draft a rule →
`spf_preview_rule` → SHOW THE USER THE DIFF → only then `spf_apply_rule`
with the returned token → `spf_run_feed` → verify a row with
`spf_debug_row`. Applying without a preview is structurally impossible —
the apply call requires the preview token for the exact rule text.

## "What rules do I have?" — list, reorder, delete

`spf_list_rules` returns a feed's rules in the order they RUN: every
Exclude rule first (type `exclude`, by position), then the Set and Replace
rules (type `custom`, by position). Position is counted within a type, so
an exclude rule and a custom rule can both be position 1. A rule that is
off does not run; a later rule that writes the same field wins. Margin-tier
rules come apart under `margin_tier_rules` (change those with
`spf_set_margin_tiers`). Read the list before adding, changing, reordering
or deleting a rule.

- Reorder: `spf_apply_rule` with `action: reorder` and `rule_ids` = EVERY
  rule of one type in the new order (one type at a time; a partial list
  moves nothing).
- Delete: offer `deactivate` first (it keeps the rule). `action: delete`
  changes nothing without `confirm: true`, sent only after the user
  agrees; the answer carries the rule text that recreates it.

## A rule is refused (guard rails)

`spf_preview_rule` and `spf_apply_rule` refuse a rule whose text would be
read as something other than what was written, and answer with ONE sentence
that says what to write instead. Relay that sentence to the user, fix the
rule text as it says, and preview again. Do not reword the rule until it
happens to pass. What is refused:

- An Exclude with no condition that can be read (it would exclude every
  product): `Exclude when price > 32` (no marker), `Exclude if …`, a condition in
  parentheses or after "not". Write `Exclude when [G]price > 32`.
- A field marker on the wrong side: `price[G]` or `G[price]`. Write
  `[G]price`.
- Conditions joined with "or" (or `||`). Rules have no "or": everything
  after it would be read as part of the value. **Express OR as separate
  rules, one per condition** (two Exclude rules; or two Set rules writing
  the same value). For several values of ONE field, one rule with `in`
  also works: `Exclude when [D]product_type in (Samples, Gift Cards)`.
  "and" between conditions is fine: `… when [G]price > 32 and [D]vendor = Acme`.
- A condition that was not read: `when price > 5` (no marker — write
  `when [G]price > 5`), `&&` in place of "and", "if" / "where" / "unless"
  in place of "when", "not" before a condition (use `!=` or
  `does not contain`).

When the words were MEANT as the value, start the value with `[C]`: `Set
[G]title to [C]Notify when price < 10` sets exactly "Notify when price <
10". Do not use quotes for this; quote marks are stored as part of the
value and would appear in the feed.

On the REST API the same refusal is a 422 with a stable `code`:
`rule_exclude_without_condition`, `rule_field_marker_misplaced`,
`rule_or_not_supported`, `rule_condition_not_read`. The agent tools answer
with the sentence alone. Rules saved before these checks are not touched:
they still run, and are checked only when their text is written again.

## "Is everything in my feeds?" (catalog audit)

1. `spf_products` with `filter: not_in_any_feed` → the products in no feed
   at all, with the shop's feeds listed (selection mode per feed).
2. For a few of them, `spf_product` → per feed the `what`: `Rule N` (a
   merchant rule excludes it), `Product selection` (the feed's manual or
   collection selection leaves it out), `Plan allowance` (over the plan's
   cap). That names the fix: edit rule N, add to the selection, or upgrade.
3. Report counts and the one or two reasons that explain most of them. Only
   then propose a write.

## Pull a set of products out of (or into) a feed

1. Gather the Shopify product ids (`spf_products` search, or the user's
   list).
2. `spf_bulk_feed_action` with `preview: true` → show the sentence ("Exclude
   12 products from gmcfeed") and the rule text it will write.
3. On approval, call again with the `preview_token`. Then `spf_run_feed`
   (mode: regenerate) and confirm with `spf_product` on one of them.
4. Undo = the same call with `remove: true` (preview → token → apply).
   `label` works the same way and is the fast path to a bidding segment
   (`custom_label_0..4`) without writing a rule by hand.

## One-product fix

"Fix this one product's brand/title/description in the feed (don't touch
Shopify)."
→ typed field: `spf_set_overrides` (undo: `spf_restore_overrides`).
→ arbitrary source cell: `spf_set_cells` with `preview: true` first; null
restores. Both report which output columns the edit feeds
(`propagates_to`).

## Campaign segmentation via custom labels

"Label products by price band / margin tier / season for bidding."
→ bulk pattern: rules writing `[G]custom_label_N`.
→ specific products: `spf_set_overrides` with `custom_labels`.
→ margin tiers specifically: use `spf_set_margin_tiers` (next recipe) — it
manages the tier rules as a set for you.
Labels never affect approval — safe to iterate.

## Margin tiers from broad guidance (no per-SKU cost needed)

"Skincare runs ~high margin, clearance is thin — bid by margin tier."
→ `spf_set_margin_tiers` by **category**: turn the merchant's broad
guidance into tiers keyed on a source field (product_type / vendor / tags)
written to a `custom_label` slot — e.g. `high_margin` when `product_type in
(Serums, Moisturizers)`. **No per-item cost data required** — this is the
common case, since most shops don't track cost. If the shop DOES track cost,
use **band** tiers over computed margin % instead; the response's
`cost_coverage` tells you how usable bands are (with_cost / total).
→ `spf_run_feed` (regenerate) → confirm a product with `spf_debug_row`,
which names the assigned margin tier (margin → label → slot). Idempotent:
re-running replaces the tiers; `clear: true` removes them. Margin-tier rules
are managed here, not in the generic rule tools.

## Shopify metafield into the feed (product- or variant-level)

"I keep our Google item ids in a variant metafield — get them into the feed."
→ `spf_configure_metafields` with `include_discovery: true` first: it lists
the metafield definitions that actually exist in the store, each with its
level — configure from real data, never guess namespace/key. Then configure
with the full desired list (`{namespace, key, level}`) and
`trigger_extract: true`. **Sequencing is the whole trick**: the new column
(`metafield-<key>` for product level, `variant-metafield-<key>` for variant)
exists immediately but is EMPTY until the sync finishes. Poll by re-calling
the tool with no arguments until `coverage` shows `with_value > 0` — the
`sample_values` are your proof you're connected to the right data. THEN map
with `spf_update_mappings` (or use `[D]metafield-<key>` in rules) and
`spf_run_feed` → `spf_debug_row` to confirm the value in the output.
Coverage of 0 after a sync = wrong level or typo — re-check discovery.
Migration special case: mapping a metafield onto `id` changes every product
identity at once; the feed-identity guard will hold the next publish for
merchant confirmation — expected, tell the user to confirm the notice.

## First-run setup (new store, empty feed, headless store)

"My feed is empty" / "set this store up" / "my product links are wrong"
→ `spf_store_setup` (no arguments). Read three things:

1. `product_source` — what the primary feed draws from, its `products`
   count and `left_out` (active products it does not draw). The default is
   the Online Store. A store that sells through a headless storefront or
   another sales channel often has 0 products there: the feed is empty by
   design, not broken.
2. `available_sources` — every source the feed could draw from, with
   Shopify's count for each. If only `online_store` is listed, other
   sources are not available on this store yet; say so, do not work
   around it with rules.
3. `storefront.needed` — true when the feed draws products that are not on
   the Online Store and no address is set. Product links then point at the
   myshopify.com address, which channels reject for a store that sells on
   its own site.

Changing the source: call `spf_store_setup` with `product_source: { mode,
sales_channel_id }` taken from `available_sources`. Without `confirm` it
changes nothing and returns a sentence with the before/after counts. Read
that sentence to the user; on their yes, call again with `confirm: true`.
`refresh` in the answer says what happens next: `regenerate` (minutes) or
`sync` (a full product sync; watch `latest_sync`). `feed_sources` lists what
EVERY active feed draws from; pass `feed_id` to change a feed other than
the primary.

What a store may draw from depends on its plan. A store on the free plan
draws from ONE source, the Online Store or one sales channel;
`paid_plan_sources` lists what a paid plan adds (all active products,
everything in Shopify) and those cannot be set on the free plan. Asking
for one returns `changed: false` with an `error` sentence (for example
"Everything in Shopify needs a paid plan. …"): relay it, nothing changed,
and do not work around it with rules.

When the answer carries `import`, the store imports from Shopify what its
feed uses (`import.line` says it: the free plan imports the products of the
source the feed uses; paid plans import everything). On such a store:

- The preview sentence gives both pairs of numbers: what the FEED draws
  now and after, and what the STORE imports now and after
  (`import_now` / `import_after`). Read all of it to the user.
- Feeds that draw the same source as the primary feed move with it: the
  sentence names them ("Your feed "…" moves with it") and the applied
  answer lists them in `moved_feeds`. Say so before the yes.
- Applying starts the import (`refresh: sync`). If an import is already
  running the answer is `refresh: pending` with a sentence: one more
  import follows by itself. Tell the user; do NOT start a sync or a
  regenerate, and do not send the change again.
- `import.notice`, when present, says the last import failed (the feed
  keeps publishing its previous products): read it to the user.

No `import` in the answer = none of the above applies to this store.

Setting the address: `spf_store_setup` with `storefront_url:
"https://example.com"` (ask the user for the address shoppers buy on;
`storefront.suggested` is Shopify's primary domain, offer it, do not assume
it). Feeds regenerate so the links change. `""` clears it.

Then `setup` says what is left: usually connecting a channel, which the
merchant does in the app (Google sign-in is theirs to do). Once Google is
connected, `POST /v1/channels/google/datafeeds` sends the feed; it never
replaces a feed Google already fetches.

## "Send my products to Google" (or any channel)

One call: `spf_send_to_channel` with `channel` (google, commission_junction,
meta, microsoft, pinterest, tiktok, amazon). The user asking is the consent;
do not ask "shall I?". Read `state` and act:

- `sending_started` — the feed now exists at the channel. Tell the user the
  country and language used, and that Google reviews new products over hours
  to days.
- `refreshing` — it was already being sent; a fresh feed is building. Poll
  `spf_run_feed` (mode: status, the `run_id` given) until completed, then
  call `spf_send_to_channel` again: that second call asks the channel to
  fetch the new file. Then say: "Google has been asked to fetch the feed
  rebuilt N minutes ago with M products."
- `publishing` — a build was already running; same as above.
- `sent` — done. `done` says how fresh the file is.
- `needs_connection` — only the user can sign in or enter credentials. Give
  them `open_url` and the `needs_you` sentence word for word; when they say
  it is done, call again.
- `needs_country` — ask which country and language, call again with them.
- `needs_setup` — `next_step` names the one missing thing.
- `manual_channel` — no direct connection to that channel. Give the user
  `feed_url` and tell them to add it as a scheduled product feed in that
  channel's own account.

It never creates a second feed at a channel that already fetches one.

## A publish is being held

`spf_feed_health` returns `publishing_held` when a run changed most product
IDs at once. That run was NOT published; the previous feed is still live.

1. Read `publishing_held.sentence` to the user. Show a few
   `sample_previous_ids` → `sample_new_ids`.
2. Ask whether the ID change was intended (a deliberate SKU or ID-mapping
   change) or an accident (a mapping edit, a rule on `id`, a metafield swap).
3. Accident: undo what changed the IDs (`spf_update_mappings` /
   `spf_apply_rule`), then `spf_run_feed`. The hold clears by itself.
4. Intended: `spf_confirm_held_publish` with `confirm: true`. Say first that
   channels will treat the products as new and their ad history starts over.

Never try to publish around a hold with `spf_run_feed`.

## Create a feed, or duplicate one

`spf_manage_feed` with `action: create` and `name` (no `feed_id`). Two
kinds:

- A NEW feed (the default) starts with the standard rules and the standard
  column mappings, NOT the primary feed's. It draws from `product_source`
  (take `mode` and `sales_channel_id` from `spf_store_setup`
  `available_sources`; omitted = the primary feed's source). Optional:
  `feed_type` (market, the default, or language), `target_market`,
  `locale`, `settings`.
- A DUPLICATE, with `copy_from: feed_N`: a clone of that feed. It carries
  the source, settings, column mappings, product selection, cell edits,
  type, market and language, and every rule as it stands (same order, on
  or off as it is; margin-tier rules are rules, so they come too). It does
  NOT carry the name, the file address, run history or channel
  connections. `settings` cannot be combined with `copy_from`.

Either way it takes two calls:

1. Call without `preview_token`. Nothing is created. You get a `sentence`
   (source, product count, what the feed starts with), `warning` when the
   primary feed has rules, mappings or cell edits a new feed would not
   have (with `duplicate_instead`), `billing` when the feed would add
   products to what the plan counts, and a `preview_token`.
2. Read the sentence, every warning and the billing line to the user.
   When warned, offer the duplicate. After their yes, call again with the
   SAME arguments and the `preview_token` (15 minutes; changed arguments
   need a new preview).

The token creates ONE feed. Sent again (a retry after a lost answer) it
creates nothing and returns that feed with `already_created: true`.

The new feed builds its first file at once and has a public `feed_url`,
but it is sent to NO channel, a duplicate included: sending is its own
step (`spf_send_to_channel` with the new `feed_id`). `spf_sync_channel`
will not pick it up before that.

Refusals to relay as they are (nothing was created):

- "Creating another feed needs a Growth, Premium or Agency plan." — the
  store's plan has one feed. Tell the user; do not retry.
- A language feed without `locale` ("A language feed needs a locale, for
  example "fr"."), with the store's own language (the primary feed is
  already in it; choose one of the store's other languages), or a `locale`
  that is not a language code.
- "Translation scopes not granted. Please re-authenticate." — the merchant
  grants this in the app; you cannot.
- A name already in use by another feed, or a `product_source` the plan or
  the store does not allow (same rules as `spf_store_setup`).

## Switch a feed off, on, or delete it

`spf_manage_feed`. Offer `deactivate` first: it keeps everything and
`activate` undoes it (`spf_list_feeds` with `include_inactive: true` shows
switched-off feeds). `delete` is permanent:

1. Call with `action: delete` only. Nothing changes. You get
   `consequences`, `preview_token` and `confirm_name`.
2. Read EVERY consequence to the user, including what is removed at the
   channel.
3. Ask the user to type the feed name. Do not fill it in for them.
4. Call again with `preview_token` and `confirm_name` as they typed it.

The primary feed can be neither switched off nor deleted.

## New channel launch

"What does channel X need that Google doesn't?"
→ `spf_channel_status` for what's connected → compare requirements
(see gmc-field-requirements.md and channel-quirks.md) → gap-check with
`spf_feed_products` searches for missing fields before connecting.

## Pre-holiday readiness

"Audit images, availability, prices, shipping across every channel;
prioritized fix list."
→ health + findings per feed → `spf_feed_products` spot-checks →
one prioritized list: config fixes first, then rules, then per-product.

## Write etiquette (always)

1. **Preview before apply** — rules require it (token); cells offer it
   (`preview: true`); use it whenever the user hasn't seen the change.
2. **Named changes only** — vague asks ("clean up my feed") get
   investigation and a proposal, not writes.
3. **Small batches** — overrides/restores take ≤25 products per call;
   chunk larger sets and say you're chunking.
4. **Close the loop** — after writes: `spf_run_feed` (regenerate) → poll
   status → verify with `spf_feed_health` / `spf_debug_row`. Report
   evidence, not intentions. When the answer to a rule change (rules, bulk
   feed actions, margin tiers) says publishing is automatic, skip
   `spf_run_feed` for that change: the store publishes about 30 seconds
   after the last change. Wait, then verify. An answer that does not say
   so (overrides, cell edits and mappings today) still needs
   `spf_run_feed`.
5. **Everything is auditable** — writes land in the shop's audit trail;
   tell the user what you changed and how to undo it (restore / null /
   deactivate).
6. **One sync at a time** — respect in-flight refusals; poll
   `spf_channel_status` instead of retrying.

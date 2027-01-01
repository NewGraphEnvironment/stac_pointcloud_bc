# Registering the December 2026 items

## Outcome

The 4,234 items the 2026-12-06 monthly run published are now served by the API. The run
uploads to the bucket and does not register: registration is a separate step, run by hand
(`maintaining.md`, "Monthly update"). `stacs register --mode drift` added the items on
2027-01-01 (UTC), and `stacs verify` afterwards reports `IN SYNC`.

The served collection changed with them: it no longer carries `version` ("0.5.0") or the
version extension. A month that adds items publishes a `collection.json` with no `version`
until the next release stamps one (`maintaining.md`), and the API now serves that body.

## Measurement

| | before | after |
|---|---|---|
| published | 178,516 | 178,516 |
| registered | 174,282 | 178,516 |
| missing | 4,234 | 0 |
| changed | 0 | 0 |
| orphaned | 0 | 0 |
| collection | changed | same |
| queryables missing, changed | 0, 0 | 0, 0 |

- The missing ids equal the item objects written to the bucket in December, as sets; all
  4,234 were written on 2026-12-06, in the monthly run.
- Three of the new items, the first, middle and last of the list, each answer 200 at
  `/collections/stac-pointcloud-bc/items/<id>`, with a `laz` asset.
- stacs 0.8.0: `verify` took 20 min 26 s, the dry run 19 min 17 s, the register 26 min 42 s
  (it compares the whole catalogue again when the collection changed), and the closing
  `verify` 19 min 29 s.

## Evidence

- [registered_ids.txt](registered_ids.txt): the 4,234 ids added, one a line.
- `verify_before.txt`, `register_dryrun.txt`, `register.txt`, `verify_after.txt`: the output of
  each command, in order, with the ssh target replaced by `<STACS_HOST>`.

To undo it, `stacs remove --ids-file` takes this list. It refuses an id the published
`collection.json` still links, so the collection is published without those items first.

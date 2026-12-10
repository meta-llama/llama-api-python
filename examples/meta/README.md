# Meta Model API: publish each model's facts in its /v1/models listing

- Upstream spec: Meta Model API docs https://dev.meta.ai/docs/models
  (`GET /v1/models` on `https://api.meta.ai/v1`; model table publishes context
  windows — Muse Spark 1.3 at 1,048,576); SDK `meta-llama/llama-api-python`.
- Deliverables: `client/check.ts` (reference client, bun/node) and `server/`
  (a listing item whose `describedby` carries a model-layer facts document in
  the published shape, contract H4; context follows the docs' model table).
- Integration point (host side): the `/v1/models` response builder — one
  descriptor per item from the route's own facts (H1-H5); client precedence
  is C4.
- Verification: `bun client/check.ts server/listing.json muse-spark-1.3` prints
  `{"model":"muse-spark-1.3","layer":"model","context":1048576,"output":8192}`
  with digest and size verified.

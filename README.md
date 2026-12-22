# confidential-finite-private

Measured Tinfoil deployment configuration for Finite Private inference.

The outer deployment identity is model-independent: `finite-private`. The
container is a relay: it runs the limiter and no model, and sends each call to
Tinfoil's inference API. Callers keep their address, key and model name; the
model that answers is `FINITE_PRIVATE_UPSTREAM_MODEL` in `tinfoil-config.yml`.

This satellite contains only the reviewed deployment manifest and the release
workflows that measure and publish it. Source code and the production cutover
runbook live in `finitecomputer/finite-mono`.

Required Tinfoil secret names:

- `VLLM_INTERNAL_API_KEY`: a key of Tinfoil's inference API
- `FINITE_USAGE_API_SERVICE_KEY`
- `FINITE_PRIVATE_METRICS_TOKEN`

Never commit secret values. Every container release must pin image digests,
then publish measured
`tinfoil-deployment.json` and `tinfoil.hash` assets before deployment.


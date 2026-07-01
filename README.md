# Open Free LLM Catalog

Open Free LLM Catalog is a public, versioned catalog of free-tier LLM provider metadata.

It is intended for routers, gateways, local tools, and developers who need machine-readable provider facts: model IDs, auth methods, API shapes, free-tier limits where known, capabilities, quirks, deprecations, and provider documentation links.

The catalog powers [SteadyRoute](https://github.com/apuslabs/steadyroute), but it is designed to be useful outside SteadyRoute as well.

> The catalog documents provider-facing facts. It does not grant permission to use any provider outside that provider's terms.

## What the Catalog Tracks

Provider metadata can include:

- Provider name and auth method.
- Model IDs.
- API shape.
- Free-tier limits where known.
- Context limits.
- Streaming support.
- Tool-call support.
- JSON/schema quirks.
- Retryable error behavior.
- Deprecation or removal notes.
- Region and network notes.
- Terms of Service reference links.

## Data Trust Model

Free-tier provider behavior changes often. The catalog should prefer transparent uncertainty over fake precision.

Fields may be marked as:

- `known`: verified from provider documentation or direct reliable evidence.
- `estimated`: inferred from behavior or partial provider information.
- `unknown`: not known.
- `community-reported`: reported by users and awaiting stronger verification.

Consumers should treat catalog data as best-effort metadata, not as a provider guarantee.

## Structure

```text
schema/
  catalog.schema.json
catalog/
  providers/
examples/
  provider.example.yaml
```

## Example Provider Entry

See [examples/provider.example.yaml](examples/provider.example.yaml).

## Contributing

Small, specific PRs are preferred.

Good contributions include:

- Updated model IDs.
- Provider limit changes.
- New or removed free-tier models.
- Context window corrections.
- Tool-call or streaming behavior updates.
- JSON schema quirks.
- Retryable error classifications.
- ToS or documentation link updates.

Before opening a PR:

- Use `unknown` when a field is not known.
- Mark community observations as `community-reported`.
- Include links or reproduction notes where possible.
- Do not add instructions for bypassing limits or access controls.

## Compliance

The catalog records public/provider-facing facts and community observations. It does not provide accounts, credentials, capacity, or permission to use any provider.

Users and downstream tools are responsible for following each provider's Terms of Service.

## License

MIT

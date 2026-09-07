# Welcome to the Phaseo Wiki

Phaseo is a unified AI gateway and model intelligence platform for teams building with AI APIs.

Use Phaseo to:

- Route requests through one OpenAI-compatible API.
- Compare models by quality, price, context length, latency, throughput, and provider coverage.
- Track usage, spend, and reliability across teams and apps.
- Build with SDKs, management APIs, and routing controls.

## Get started

- [Website](https://phaseo.app)
- [Documentation](https://phaseo.app/docs/v1)
- [API reference](https://phaseo.app/docs/v1/api-reference/introduction)
- [Repository and quickstart](https://github.com/phaseoteam/Phaseo#quickstart)

## Project structure

Phaseo is a pnpm and Turborepo monorepo. The web app uses Next.js, React, and Tailwind CSS; the gateway runs on Cloudflare Workers with Hono.

| Directory | Purpose |
| --- | --- |
| [`apps/web`](https://github.com/phaseoteam/Phaseo/tree/main/apps/web) | Website, dashboard, and model catalog. |
| [`apps/api`](https://github.com/phaseoteam/Phaseo/tree/main/apps/api) | Gateway API. |
| [`apps/docs`](https://github.com/phaseoteam/Phaseo/tree/main/apps/docs) | Documentation and OpenAPI reference. |
| [`packages/sdk`](https://github.com/phaseoteam/Phaseo/tree/main/packages/sdk) | Client and Agent SDKs. |
| [`packages/data/catalog`](https://github.com/phaseoteam/Phaseo/tree/main/packages/data/catalog) | Model, provider, pricing, and benchmark data. |
| [`examples`](https://github.com/phaseoteam/Phaseo/tree/main/examples) | Example apps and integrations. |
| [`scripts`](https://github.com/phaseoteam/Phaseo/tree/main/scripts) | Validation, release, and maintenance tooling. |

See the [README](https://github.com/phaseoteam/Phaseo#local-development) for local development instructions.

## Contributing

Contributions are welcome across the gateway, web app, docs, SDKs, examples, and catalog data. You can add missing models, update benchmark scores, report bugs, suggest features, or improve the platform.

Read the [Contributing Guide](https://github.com/phaseoteam/Phaseo/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/phaseoteam/Phaseo/blob/main/CODE_OF_CONDUCT.md) before opening a pull request.

## Community

- [GitHub Issues](https://github.com/phaseoteam/Phaseo/issues)
- [X](https://x.com/phaseoteam)
- [Discord](https://discord.gg/aQyywCvgZ5)

## License

Phaseo's core applications are licensed under AGPL-3.0. Client SDKs are licensed separately under MIT. See the [LICENSE](https://github.com/phaseoteam/Phaseo/blob/main/LICENSE) and individual SDK license files for full terms.

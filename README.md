# Prism SDK

**TypeScript endpoint-construction helper for Prism AI services.**

Maintained by [Prism AI Labs](https://github.com/prismai-labs). Currently at `v0.1.0` as an early-stage URL helper rather than a full HTTP client or published registry package.

[Prism AI Labs](https://github.com/prismai-labs) · [Prism AI Docs](https://github.com/prismai-labs/prism-docs) · [Main Prism AI Repo](https://github.com/prismai-labs/Prism-Ai)

---

## Current Capabilities

- **`PrismClientOptions`**: Accepts a `baseUrl` string and an optional `apiKey`.
- **`PrismClient`**: Normalizes trailing slashes on `baseUrl` and exposes `getEndpoint(path)` to join endpoint paths cleanly.

> **Scope Note (`v0.1.0`):** `PrismClient` currently formats endpoint URLs only. It does not perform HTTP requests, attach auth headers, validate responses, or use `apiKey` at runtime.

## Quick Start

Requires **Node.js 22+** and **npm**.

```bash
git clone https://github.com/prismai-labs/prism-sdk.git
cd prism-sdk
npm install
npm run lint
npm test
npm run build
```

## Usage Example

```ts
import { PrismClient } from "./dist/index.js";

const client = new PrismClient({
  baseUrl: "https://api.example.com/",
});

console.log(client.getEndpoint("/v1/health"));
// https://api.example.com/v1/health
```

## Repository Layout

| Path | Description |
| --- | --- |
| `src/index.ts` | `PrismClient` and `PrismClientOptions` implementation |
| `tsconfig.json` | TypeScript compiler settings |
| `package.json` | Package metadata and npm scripts |
| `.github/workflows/ci.yml` | Continuous integration checks on `main` |
| `LICENSE` | MIT License |

## License

Released under the [MIT License](LICENSE).

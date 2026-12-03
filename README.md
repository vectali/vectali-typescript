<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali TypeScript SDK

Official Node.js & TypeScript client for converting raster artwork to clean SVG, PDF, EPS, and DXF vectors. Requires Node.js 20+ and TypeScript 5.9+.

[Documentation](https://vectali.com/docs/) · [Code Examples](https://vectali.com/docs/code-examples/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api)

## Install

Install from this GitHub release (`v0.3.1`):

```bash
git clone --branch v0.3.1 https://github.com/vectali/vectali-typescript.git
cd vectali-typescript && npm install && npm run build
```

> Every Vectali account includes **3 free hosted API trial conversions** so you can test end-to-end before choosing a plan.

## Quickstart

```ts
import { readFile, writeFile } from "node:fs/promises";
import { Vectali } from "@vectali/sdk"; // or "./dist/index.js" when built from source

const client = new Vectali({ apiKey: process.env.VECTALI_API_KEY! });
const result = await client.convert(await readFile("logo.png"), { filename: "logo.png" });

await writeFile("logo.svg", result.svg, "utf8");
await writeFile("logo.pdf", (await client.download(result.conversionId, "pdf")).bytes);
```

## Key Methods

| Method | Description |
| --- | --- |
| `client.convert(input, options?)` | Accepts `File`, `Blob`, `Uint8Array`, or `ArrayBuffer`. Options: `filename`, `contentType`, `idempotencyKey`, `signal`. |
| `client.download(conversionId, format, options?)` | Downloads `"svg"`, `"pdf"`, `"eps"`, or `"dxf"` as `{ bytes: Uint8Array, contentType }`. Free after conversion. |
| `client.getAllowance(options?)` | Returns current monthly plan allowance, granted credits, and remaining free trial conversions. |
| `new Vectali().health(options?)` | Public health check; sends no `Authorization` header. |

- Constructor options: `{ apiKey?, baseUrl?, timeoutMs? }` (defaults to `260_000` ms).
- Failed requests throw `ApiError` with `status`, `details`, and response headers (`X-Vectali-Request-Id`, `Retry-After`).
- Results use camelCase (`conversionId`, `allowanceUsedThisCall`). Lower-level `createClient`, `convertImage`, and `getVector` remain exported for compatibility.

## Limits & Billing

| Limit | Value |
| --- | --- |
| Input formats | PNG, JPG, GIF, BMP, WebP |
| Output formats | SVG, PDF, EPS, DXF |
| Max file size | 10 MiB |
| Max resolution | 4,000,000 pixels (4096 px max per side) |
| Billing | 3 free hosted trial conversions included; 1 credit per successful conversion, downloads are free |

- **Idempotent retries:** Every conversion accepts an `Idempotency-Key` (auto-generated UUID v4 if omitted). Reuse the same key and image bytes after an uncertain network error to avoid double-charging.
- **No automatic retries:** Failed requests raise a structured error with HTTP status, `X-Vectali-Request-Id`, and `Retry-After`.
- **Server-side only:** Keep `VECTALI_API_KEY` in server environment variables, never in browser code, prompts, or Git.
- **Safe transport defaults:** 260-second timeout, redirects disabled, and cookies ignored.

---

Apache-2.0 · Source & tests in [vectali/api-tooling](https://github.com/vectali/api-tooling) (`v0.3.1`).

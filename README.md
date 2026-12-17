<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali TypeScript SDK

Official Node.js & TypeScript client for converting raster artwork to clean SVG, PDF, EPS, and DXF vectors. Requires Node.js 20+ and TypeScript 5.9+. The SDK has no external runtime dependencies.

[Documentation](https://vectali.com/docs/) · [Code Examples](https://vectali.com/docs/code-examples/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api)

## Install

```bash
npm install @vectali/sdk
```

## Quickstart

```ts
import { readFile, writeFile } from "node:fs/promises";
import { Vectali } from "@vectali/sdk";

const client = new Vectali({ apiKey: process.env.VECTALI_API_KEY! });
const result = await client.convert(await readFile("logo.png"), { filename: "logo.png" });

await writeFile("logo.svg", result.svg, "utf8");
await writeFile("logo.pdf", (await client.download(result.conversionId, "pdf")).bytes);
```

## Key Methods

| Method | Description |
| --- | --- |
| `client.convert(input, options?)` | Accepts `File`, `Blob`, `Uint8Array`, or `ArrayBuffer`. Options: `filename`, `contentType`, and `idempotencyKey`. |
| `client.download(conversionId, format, options?)` | Downloads `"svg"`, `"pdf"`, `"eps"`, or `"dxf"` as `{ bytes: Uint8Array, contentType }`. Free after conversion. |
| `client.getAllowance(options?)` | Returns current monthly plan allowance, granted credits, and remaining free trial conversions. |
| `new Vectali().health(options?)` | Public health check; sends no `Authorization` header. |

- Constructor options: `{ apiKey?, baseUrl?, timeoutMs? }` (defaults to `260_000` ms).
- Failed requests throw `ApiError` with `status`, `details`, and response headers (`X-Vectali-Request-Id`, `Retry-After`).
- Results use camelCase (`conversionId`, `allowanceUsedThisCall`). Use `createClient` as a factory or call `client.convertImage` and `client.getVector` with request objects.

## Pricing

Every verified account includes **3 free lifetime hosted trial conversions**. No credit card required.

[Monthly API plans](https://vectali.com/pricing/#api) range from **$19/month for 500 conversions** (about $0.038 per image) to **$1,199/month for 100,000 conversions** (about $0.012 per image). These rates assume you use the full monthly allowance. The REST API, SDKs, CLI, and MCP share one allowance.

One credit covers one successful new conversion. Failed conversions use no credits. Stored conversions include **SVG, PDF, EPS, and DXF** downloads. With `store=false`, you get the SVG immediately and cannot download any format later.

## Image limits

The hosted API and remote MCP accept PNG, JPG, GIF, BMP, and WebP files up to **10 MiB**, **36 MP**, and **8,192 px per side**. If an image exceeds **4 MP** or **4,096 px per side**, the service automatically resizes it to fit both limits before tracing.

## Requests and retries

- **Idempotent retries:** Every conversion accepts an `Idempotency-Key` (auto-generated UUID v4 if omitted). For stored conversions, retry with the same key, image bytes, and cleanup options to recover the result without using another credit.
- **No automatic retries:** Failed requests raise a structured error with HTTP status, `X-Vectali-Request-Id`, and `Retry-After`.
- **Server-side only:** Keep `VECTALI_API_KEY` in server environment variables, never in browser code, prompts, or Git.
- **Safe transport defaults:** 260-second timeout, redirects disabled, and cookies ignored.

---

Apache-2.0 · Source & tests in [vectali/api-tooling](https://github.com/vectali/api-tooling) (`v0.5.0`).

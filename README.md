# Vectali TypeScript SDK

A Forge-generated client with native multipart uploads and byte-preserving vector downloads. Node.js 26+ and TypeScript 6+ (ESNext/DOM libraries).

Install from source until package-registry publication:

```sh
git clone https://github.com/vectali/vectali-typescript.git
cd vectali-typescript && npm install && npm test
```

```ts
import { readFile, writeFile } from "node:fs/promises";
import { createClient } from "./dist/index.js";
const client = createClient({ token: process.env.VECTALI_API_KEY! });
const allowance = await client.getAllowance();
const result = await client.convertImage({
  image: new Blob([await readFile("logo.png")]),
  filename: "logo.png",
  idempotencyKey: "your-unique-request-uuid",
});
await writeFile("logo.svg", result.svg);
const pdf = await client.getVector({ conversionId: result.conversionId, format: "pdf" });
await writeFile("logo.pdf", pdf.bytes);
```

Uploads support PNG/JPG/GIF/BMP/WebP, 10 MiB, 4 million pixels and 4096 per side. A successful conversion spends one existing API credit; downloads do not. Reuse both key and image bytes on retries. There are no automatic retries. Keep API keys out of browser apps, prompts, Git and logs. Failed responses throw ApiError with status, details and response headers (request ID, Retry-After). RequestOptions supports AbortSignal and onResponse.

The SDK uses camelCase results (conversionId, allowanceUsedThisCall); JSON wire names use snake_case. Forge generates every HTTP operation, including multipart uploads and binary downloads. Vectali's thin wrapper validates inputs, requires retry keys and supplies safe defaults. [Generation source and provenance](https://github.com/vectali/api-tooling).

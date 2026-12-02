# Vectali TypeScript SDK

A Forge-generated client with native multipart uploads and byte-preserving vector downloads. Node.js 20+ and TypeScript 5.9+ (ES2022/DOM libraries).

Install from source until package-registry publication:

```sh
git clone https://github.com/vectali/vectali-typescript.git
cd vectali-typescript && npm install && npm test
```

```ts
import { readFile, writeFile } from "node:fs/promises";
import { Vectali } from "./dist/index.js";
const client = new Vectali({ apiKey: process.env.VECTALI_API_KEY! });
const result = await client.convert(await readFile("logo.png"), { filename: "logo.png" });
await writeFile("logo.pdf", (await client.download(result.conversionId, "pdf")).bytes);
```

convert accepts Blob/File (inferring File.name), Uint8Array or ArrayBuffer plus filename, contentType and idempotencyKey options. health(call?) and getAllowance(call?) accept RequestOptions directly. download(id, format, call?) returns {bytes, contentType}. createClient, convertImage and getVector remain available for existing code. Timeout defaults to 260,000 ms; timeoutMs overrides it. Redirects and cookies are disabled. Uploads support PNG/JPG/GIF/BMP/WebP, 10 MiB, 4 million pixels and 4096 per side. A successful conversion spends one existing API credit; downloads do not. Idempotency keys are optional; omitted keys are UUID v4 values. Supply and reuse both key and image bytes on retries. Create a client without a token to call public health(); public operations never send Authorization. There are no automatic retries. Keep API keys out of browser apps, prompts, Git and logs. Failed responses throw ApiError with status, details and response headers (request ID, Retry-After). RequestOptions supports AbortSignal and onResponse.

The SDK uses camelCase results (conversionId, allowanceUsedThisCall); JSON wire names use snake_case. Forge generates every HTTP operation, including multipart uploads and binary downloads. Vectali's thin wrapper validates inputs, generates UUID v4 retry keys when omitted and supplies safe defaults. [Generation source and provenance](https://github.com/vectali/api-tooling).

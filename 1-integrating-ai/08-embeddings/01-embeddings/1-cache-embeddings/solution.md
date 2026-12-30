```ts
import { createHash } from "node:crypto";

type EmbedFn = (texts: string[], inputType: "query" | "document") => Promise<number[][]>;

export function withCache(embed: EmbedFn, model: string): EmbedFn {
  const cache = new Map<string, number[]>();
  const keyOf = (text: string, inputType: string) =>
    createHash("sha256").update(`${model}\n${inputType}\n${text}`).digest("hex");

  return async (texts, inputType) => {
    const missing = [...new Set(texts.filter((t) => !cache.has(keyOf(t, inputType))))];
    if (missing.length > 0) {
      const vectors = await embed(missing, inputType);
      missing.forEach((text, i) => cache.set(keyOf(text, inputType), vectors[i]));
    }
    return texts.map((t) => cache.get(keyOf(t, inputType))!);
  };
}
```

With the test from the task, it prints `4`.

The first call sends two texts. The second call sends only the final-sale text, because the refunds text is cached. The third call sends the refunds text again, because it's a `query` this time: Voyage adds a different instruction for queries, so the vector is different. That's why the key includes `inputType`.

The key also includes the model name. If you switch models, every text misses the cache and gets re-embedded, which is exactly what you want, since vectors from different models can't be compared.

Hashing keeps the keys short no matter how long the text is. In production you'd keep the cache in your database (a `content_hash` column next to the vector) instead of a `Map`, so it survives restarts.

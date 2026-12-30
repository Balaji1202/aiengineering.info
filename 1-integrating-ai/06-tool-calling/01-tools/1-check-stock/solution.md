```ts
import Anthropic from "@anthropic-ai/sdk";
import { z } from "zod";

const client = new Anthropic();

const stock: Record<string, { available: number; restockDate: string | null }> = {
  "LMP-BRS-T": { available: 0, restockDate: "2027-01-12" },
  "TBL-OAK-S": { available: 14, restockDate: null },
};

function checkStock(sku: string) {
  return stock[sku] ?? null;
}

const tools: Anthropic.Tool[] = [
  {
    name: "check_stock",
    description:
      "Check how many units of a product are in stock, and when it will be restocked if it's sold out. " +
      "Call it when a customer asks whether something is available or when it will be back.",
    input_schema: {
      type: "object",
      properties: {
        sku: { type: "string", description: "The product SKU, e.g. LMP-BRS-T" },
      },
      required: ["sku"],
    },
  },
];

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  tools,
  messages: [{ role: "user", content: "Is the brass table lamp (LMP-BRS-T) in stock?" }],
});

if (response.stop_reason !== "tool_use") {
  console.log("No tool call:", response.stop_reason);
} else {
  const CheckStockInput = z.object({ sku: z.string() });
  for (const block of response.content) {
    if (block.type === "tool_use" && block.name === "check_stock") {
      const { sku } = CheckStockInput.parse(block.input);
      console.log(`check_stock(${sku}) ->`, checkStock(sku));
    }
  }
}
```

A typical result:

```
check_stock(LMP-BRS-T) -> { available: 0, restockDate: '2027-01-12' }
```

The description says both what the tool returns *and* when to call it ("when a customer asks whether something is available or when it will be back"). The property description includes an example SKU, which helps the model pass the code rather than the product name.

The model hasn't answered the customer yet; it has only asked for data. In [The tool loop](info:tool-loop) you'll send this result back so it can write the reply.

importance: 3

---

# What will this photo cost?

Customers attach photos straight from their phones: 4032×3024 pixels, sometimes several per email. Before you send them, you want to know what they cost.

On current models, an image costs `ceil(width / 28) × ceil(height / 28)` tokens. An image larger than 2,576 pixels on its long edge, or costing more than 4,784 tokens, is first scaled down, keeping its aspect ratio, to the largest size that fits both limits.

Write `imageTokens(width, height)` that returns the size the model will see and the tokens it costs. Then print the cost of a 1280×720 screenshot, a 1920×1080 screenshot, and a 4032×3024 photo. You don't need an API key.

importance: 4

---

# A URL allowlist

Larkspur's support agent has a `fetch_tracking_page(url)` tool so the model can read a carrier's tracking page. It should only ever fetch pages from UPS, FedEx or USPS.

Write `isAllowedUrl(raw: string): boolean`. It must accept `https` URLs on `ups.com`, `fedex.com`, `usps.com` and their subdomains, and reject everything else. Your function should pass all these cases:

```ts
const tests: [string, boolean][] = [
  ["https://www.ups.com/track?tracknum=1Z999", true],
  ["https://tools.usps.com/go/TrackConfirmAction?tLabels=9400", true],
  ["http://www.ups.com/track", false],
  ["https://ups.com.evil.example/track", false],
  ["https://evilups.com/track", false],
  ["https://www.ups.com@evil.example/track", false],
  ["https://fedex.com:8443/", false],
  ["javascript:alert(1)", false],
  ["not a url", false],
];
```

Then answer: is there a design for this tool that doesn't need the check at all?

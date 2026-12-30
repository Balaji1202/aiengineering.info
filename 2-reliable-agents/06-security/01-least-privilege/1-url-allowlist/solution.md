```ts
const ALLOWED_HOSTS = ["ups.com", "fedex.com", "usps.com"];

function isAllowedUrl(raw: string): boolean {
  let url: URL;
  try {
    url = new URL(raw);
  } catch {
    return false;   // not a URL at all
  }
  if (url.protocol !== "https:") return false;
  if (url.username || url.password) return false;
  if (url.port !== "") return false;
  const host = url.hostname.toLowerCase();
  return ALLOWED_HOSTS.some((allowed) => host === allowed || host.endsWith(`.${allowed}`));
}

```

Every case passes:

```
pass  https://www.ups.com/track?tracknum=1Z999
pass  https://tools.usps.com/go/TrackConfirmAction?tLabels=9400
pass  http://www.ups.com/track
pass  https://ups.com.evil.example/track
pass  https://evilups.com/track
pass  https://www.ups.com@evil.example/track
pass  https://fedex.com:8443/
pass  javascript:alert(1)
pass  not a url
```

The traps are in the string checks people try first:

- `raw.includes("ups.com")` accepts `https://ups.com.evil.example`.
- `host.endsWith("ups.com")` accepts `evilups.com`. Compare to the exact host, or require a dot before it.
- `raw.startsWith("https://www.ups.com")` accepts `https://www.ups.com@evil.example`, where `www.ups.com` is a username and the real host is `evil.example`.

Parsing with `new URL` and comparing `hostname` avoids all three. Redirects are one more hole: if the fetch follows a redirect to another host, the check was for nothing. Pass `redirect: "manual"` to `fetch` and check any `Location` header the same way.

**The better design** takes no URL at all:

```ts
type TrackingInput = { carrier: "ups" | "fedex" | "usps"; trackingNumber: string };
```

Your code validates the tracking number's format and builds the URL from a fixed template per carrier. The model can't point the tool at any other host, because the host isn't an argument.

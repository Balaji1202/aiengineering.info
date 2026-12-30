```ts
const OUR_HOSTS = ["larkspurhome.example"];

function isOurs(raw: string): boolean {
  try {
    const url = new URL(raw);
    const host = url.hostname.toLowerCase();
    return url.protocol === "https:" &&
      OUR_HOSTS.some((h) => host === h || host.endsWith(`.${h}`));
  } catch {
    return false;   // relative or malformed: don't render it
  }
}

function filterLinks(markdown: string): string {
  return markdown
    // images: ![alt](url) -> drop foreign images entirely
    .replace(/!\[([^\]]*)\]\(([^)\s]*)[^)]*\)/g, (match, alt: string, url: string) =>
      isOurs(url) ? match : `[image removed: ${alt}]`)
    // links: [text](url) -> keep the text, drop the foreign URL
    .replace(/\[([^\]]*)\]\(([^)\s]*)[^)]*\)/g, (match, text: string, url: string) =>
      isOurs(url) ? match : text)
    // bare URLs that a chat UI might auto-link
    .replace(/https?:\/\/[^\s)]+/g, (url) => (isOurs(url) ? url : "[link removed]"));
}

console.log(filterLinks(reply));
```

```
Your return label is ready: [download it](https://www.larkspurhome.example/returns/L-A-10234).
![sofa](https://cdn.larkspurhome.example/img/sofa.jpg)
[image removed: ]
More details at our partner.
Or visit [link removed]
```

Images are handled before links, because the link pattern also matches the `[alt](url)` part of an image.

The filter is deliberately an allowlist: it doesn't try to recognize "bad" URLs, it only lets through hosts you own. `larkspurhome.example.evil.example` fails because the check compares the whole hostname, or a suffix that starts with a dot.

Regex-based Markdown filtering has limits: reference-style links (`[text][1]` with `[1]: url` elsewhere), raw HTML `<img>` tags, and other syntax your renderer supports can slip past. In production, do the filtering where the Markdown becomes HTML: configure your Markdown renderer to drop raw HTML and pass every link and image URL through `isOurs`, and add a Content Security Policy whose `img-src` allows only your own hosts, so the browser itself refuses foreign images.

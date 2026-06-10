[Cookie Security Flags Checker](https://apify.com/scrappy_garden/cookie-security-flags-checker?fpr=data)

Audit `Set-Cookie` response headers for common security attributes:

- `Secure`
- `HttpOnly`
- `SameSite` (`Lax` / `Strict` / `None`)
- Prefix rules for `__Host-` and `__Secure-`

The Actor produces **per-cookie** dataset items with warnings/errors, and writes `SUMMARY` + `REPORT` into the default key-value store.

## Output

Each dataset item represents either:

- One cookie (when at least one `Set-Cookie` header exists), or
- A single “no cookies” record (when none exist)

Fields include `cookieName`, `secure`, `httpOnly`, `sameSite`, `domain`, `path`, `prefix`, `securityScore`, and `issues`.

## Input

- **Start URLs**: one or more URLs to request.
- **Follow redirects**: follow redirects to final URL before analyzing.
- **Proxy**: optional Apify proxy.

## Run locally

```
$apify run
```

## Notes

- Cookie *values* are **not stored** (only `valueLength`) to reduce risk of capturing sensitive data.
- This Actor checks cookie attribute presence; it does not validate application logic.

 

## Quick start

Store page: [https://apify.com/scrappy_garden/cookie-security-flags-checker](https://apify.com/scrappy_garden/cookie-security-flags-checker)

Paste this into **Input** and click **Run**:

```
{
  "startUrls": [
    {
      "url": "https://example.com/"
    }
  ],
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Outputs (what you get)

- **Dataset**: Dataset items typically include fields like: `startUrl`, `finalUrl`, `statusCode`, `redirected`, `cookieName`, `secure`, `httpOnly`, `sameSite`, `domain`, `path`.
- **Key-value store**: `REPORT`, `SUMMARY`

## Tips (trust + predictable results)

- Start with 1–3 URLs to validate behavior, then scale up.
- If a target blocks requests, enable Proxy and/or slow down concurrency in Input.
- Use the `SUMMARY` / `REPORT` keys (when present) for automation pipelines and monitoring.

## Related actors

- broken-link-checker ([https://apify.com/scrappy_garden/broken-link-checker](https://apify.com/scrappy_garden/broken-link-checker))
- canonical-url-checker ([https://apify.com/scrappy_garden/canonical-url-checker](https://apify.com/scrappy_garden/canonical-url-checker))
- meta-tag-analyzer ([https://apify.com/scrappy_garden/meta-tag-analyzer](https://apify.com/scrappy_garden/meta-tag-analyzer))
- security-headers-checker ([https://apify.com/scrappy_garden/security-headers-checker](https://apify.com/scrappy_garden/security-headers-checker))

## Search keywords

cookie security flags checker, cookie security flags checker - audit secure/httponly/samesite on set-cookie, website audit, seo
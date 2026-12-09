# Cache Proxy

A small caching proxy for Cloudflare Workers. Put it in front of any origin, such as an image CDN, a slow API or a static file host. Responses are stored in the Cloudflare edge cache, query strings are filtered through an allow-list so they can't be used to bust the cache, and unwanted response headers are stripped.

```
https://cdn.example.com/photos/cat.jpg?w=800&fit=crop&utm_source=x
        │
        ▼  only allowed params are kept, then sorted
https://your-origin.com/photos/cat.jpg?fit=crop&w=800
        │
        ▼  HIT → served from the edge cache · MISS → fetched, then cached
```

- **Zero config beyond one variable.** Set `BASE_URL` and deploy.
- **Query param allow-list.** Only the params and values you allow reach the origin and the cache key. Junk params (`?utm_…`, `?v=random`) can't create new cache entries or run up the origin's bill.
- **Stable cache keys.** Allowed params are sorted, so `?w=800&h=600` and `?h=600&w=800` share one cache entry.
- **Header stripping.** Remove headers such as `set-cookie`, `server` or `x-powered-by` from proxied responses.

## Deploy

Needs Node (see `.nvmrc`) and pnpm.

```sh
pnpm install
pnpm wrangler login
pnpm run deploy
```

Then set the variables below in the Cloudflare dashboard (**Workers & Pages → your Worker → Settings → Variables and Secrets**) or in `wrangler.jsonc` under `vars`. `pnpm run deploy` uses `--keep-vars`, so variables set in the dashboard survive later deploys.

> **Use a custom domain or route.** The Workers Cache API needs one to store anything. On a `*.workers.dev` URL, requests may still be proxied but not cached. Add a custom domain under **Settings → Domains & Routes**.

## Configuration

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `BASE_URL` | **yes** | | The origin to proxy to, e.g. `images.example.com` or `https://api.example.com/v1`. `https://` is added if no scheme is given. |
| `ALLOWED_SEARCH` | no | *(all params passed through)* | The query param allow-list, see below. |
| `STRIP_HEADERS` | no | | Comma-separated response headers to remove, e.g. `set-cookie,server,x-powered-by`. |
| `KEY` | no | `stuff` | The name of the cache to use. Change it to start with an empty cache. |

### `ALLOWED_SEARCH`

The format looks like a query string. Each param lists the values it accepts, separated by `|`. `__any` accepts any value.

```
w=__any&h=__any&fit=max|crop&auto=format&q=100&blur=10
```

With that allow-list:

| Request | Forwarded to origin and cached as |
| --- | --- |
| `/a.jpg?w=800&fit=crop` | `/a.jpg?fit=crop&w=800` |
| `/a.jpg?w=800&fit=scale` | `/a.jpg?w=800` (`scale` isn't an allowed `fit`) |
| `/a.jpg?w=800&utm_source=x` | `/a.jpg?w=800` (`utm_source` isn't listed) |
| `/a.jpg?q=50` | `/a.jpg` (only `q=100` is allowed) |

Params that aren't listed, or whose value isn't allowed, are dropped silently. The request still succeeds without them. If `ALLOWED_SEARCH` is empty, the query string is passed through unchanged.

## Usage

Requests map one-to-one onto the origin:

```
https://<your-worker-domain>/<path>?<query>  →  <BASE_URL>/<path>?<filtered query>
```

For example, with `BASE_URL=images.example.com`:

```html
<img src="https://cdn.example.com/products/shoe.jpg?w=600&auto=format">
```

## How caching works

1. The incoming query string is filtered and sorted (see above), and the target URL is built.
2. The Worker looks the target URL up in the cache named by `KEY`.
3. On a **hit**, the cached response is returned. On a **miss**, the origin is fetched, and if the response is `2xx` it's stored in the background.
4. `STRIP_HEADERS` is applied to the response on the way out.

How long a response stays cached is decided by the origin's `Cache-Control` header. Responses marked `no-store`, `no-cache` or `private` aren't cached. The cache is per Cloudflare data center, so the first request in each region is a miss. Hits and misses are logged as `[HIT]` and `[MISS]`. Check them with `pnpm wrangler tail` or in the Worker's **Observability** tab.

## Good to know

- Every request is sent to the origin as a plain `GET`. The method, request headers and body aren't forwarded, so the proxy suits public, cacheable content. It isn't meant for authenticated or write APIs.
- `/` returns a `404` JSON error. `/favicon.ico` returns a small placeholder icon.
- Proxied responses keep the origin's headers, including any CORS headers, apart from those in `STRIP_HEADERS`.

## Development

```sh
pnpm dev          # wrangler dev
pnpm cf-typegen   # regenerate worker-configuration.d.ts
```

For local variables, create a `.dev.vars` file:

```
BASE_URL=images.example.com
ALLOWED_SEARCH=w=__any&h=__any&fit=max|crop
STRIP_HEADERS=set-cookie,server
```

# hvcp

static cloudflare workers template for [hvcp.aquariuslab.org](https://hvcp.aquariuslab.org/) (human value contribution and prosperity).

deploying `aquariuslab/hvcp` serves `./public` directly at `/` and `/hvcp`. no worker script runs on your account, and no cookies are set.

when a page loads `https://hvcp.aquariuslab.org/embed.js`, the script renders a monochrome mark inside `<div data-hvcp></div>` and sends the page url and origin once to `https://hvcp.aquariuslab.org/api/hvcp`. the service reads up to `512 kib` of the page to confirm the embed tag is on the matching host, then records the hostname and utc date at `https://hvcp.aquariuslab.org/api/sites`. visitor addresses are not kept.

## files

- `wrangler.toml` · cloudflare workers static assets config targeting `./public`
- `public/index.html` · root `hvcp` page
- `public/hvcp/index.html` · `/hvcp` route

## local preview

run `npx wrangler dev` from the repository root, then open `/hvcp` or `/`.

## license

unlicense / public domain. maintained by [aquarius♒︎lab](https://aquariuslab.org/).

# adloop-docs

Documentation for AdLoop and AdLoop Cloud, published with
[Mintlify](https://mintlify.com) at docs.getadloop.com (once connected).

One site for both editions on purpose: the products share their tools and
safety model, so the docs share everything except the setup paths. The
quickstart is the fork in the road; "AdLoop Cloud" and "Self-hosting"
groups hold the product-specific pages.

## Working on the docs

```bash
npm i -g mint     # once
mint dev          # local preview at localhost:3000
```

Pages are MDX; navigation lives in `docs.json`. English only for now
(decision 2026-07-22: DE only if support traffic demands it).

## Generated content — do not hand-edit

`reference/tools.mdx` is generated from the live OSS tool registry so it
can never drift from what the server actually ships:

```bash
uv run --project ../adloop python scripts/generate_tools.py
```

Regenerate after any tool or toolset change in the `adloop` repository
(sibling checkout expected at `../adloop`).

## Style

Follow the brand voice (see `../brandkit/BRAND.md`): direct,
practitioner-to-practitioner, concrete claims, numbers only when measured.
Never state tool counts in prose — they rot; the generated reference is
the only place counts may appear, because it regenerates.

## Look

- `style.css` holds the start page and the example approval card. Our own
  classes start with `al-`. Every colour has a light and a dark value.
- `snippets/approval-card.mdx` is the example card, used on the start page
  and in `concepts/safety-model.mdx`. Write amounts as `{"$1.20"}`: a bare
  `$` starts a formula in Mintlify.
- `images/icons/` holds the brand marks (Simple Icons, CC0). Files named
  `mono-*` are black and turn white on dark.
- `fonts/` holds Instrument Sans (SIL Open Font License 1.1), self-hosted so
  that no visitor's IP address goes to a font service.
- `logo/` is the mark plus the words as outlines, light and dark.

## Publishing

Mintlify deploys on push once the GitHub repo is connected in the
Mintlify dashboard. The published site auto-hosts a read MCP server at
`/mcp` (search + docs tools) — mention it in the docs themselves once live.

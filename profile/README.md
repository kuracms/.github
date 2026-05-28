# kura

A small managed content backend for sites built by AI tools and the developers around them.

You define the content shape once (in the kura admin, or via the kura MCP server from inside Cursor or Claude Code). Your client gets a clean editor for their own copy, photos and prices. Your frontend reads the published content from a tiny REST API. The content sits separately from the code, so you can rebuild the site from scratch without losing it.

Live at **[kuracms.com](https://kuracms.com)**.

## Example sites

Six open-source frontends, each reading from a real kura project. Every one is built in a different stack so it's clear that kura is the API behind the site, not the framework on top of it. Clone any of them to scaffold a real frontend - they each read from a public, read-only kura project via the same REST API your customer build would use.

| Repo | Stack | Live |
|---|---|---|
| [kura-property-example](https://github.com/kuracms/kura-property-example) | Astro + MapLibre | [property.kuracms.com](https://property.kuracms.com) |
| [kura-restaurant-example](https://github.com/kuracms/kura-restaurant-example) | Next.js + Tailwind (OpenNext on Workers) | [restaurant.kuracms.com](https://restaurant.kuracms.com) |
| [kura-salon-example](https://github.com/kuracms/kura-salon-example) | Nuxt | [salon.kuracms.com](https://salon.kuracms.com) |
| [kura-clothing-example](https://github.com/kuracms/kura-clothing-example) | SvelteKit | [clothing.kuracms.com](https://clothing.kuracms.com) |
| [kura-architecture-example](https://github.com/kuracms/kura-architecture-example) | Eleventy (static) | [hagen.kuracms.com](https://hagen.kuracms.com) |
| [kura-escape-example](https://github.com/kuracms/kura-escape-example) | Hugo (static) | [escape.kuracms.com](https://escape.kuracms.com) |

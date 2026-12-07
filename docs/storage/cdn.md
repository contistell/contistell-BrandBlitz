# CDN and Image Optimizer Hosts

contistell-BrandBlitz image assets are loaded from a single bucket path in each environment:

- Development: `http://localhost:contistell/contistell-BrandBlitz/**`
- Development loopback: `http://127.0.0.1:contistell/contistell-BrandBlitz/**`
- Production: `https://contistell/contistell-BrandBlitz/**`

`apps/web/next.config.ts` keeps `images.remotePatterns` pinned to these hosts, ports, and path prefixes so the Next.js optimizer cannot be used as a general proxy for arbitrary local services or unrelated CDN paths. Google OAuth avatars remain allowed through `https://lh3.googleusercontent.com`.

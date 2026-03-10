# bun-next-template

A minimal Next.js starter template with Bun, Biome, Tailwind CSS v4, Husky, and CI/CD.

## Stack

- **Runtime:** [Bun](https://bun.sh)
- **Framework:** [Next.js](https://nextjs.org) (App Router)
- **Styling:** [Tailwind CSS](https://tailwindcss.com) v4
- **Linting/Formatting:** [Biome](https://biomejs.dev)
- **Git Hooks:** [Husky](https://typicode.github.io/husky)
- **CI:** GitHub Actions

## Getting Started

Click **"Use this template"** on GitHub, then:

```bash
bun install
bun dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command            | Description             |
| ------------------ | ----------------------- |
| `bun dev`          | Start dev server        |
| `bun run build`    | Production build        |
| `bun start`        | Start production server |
| `bun run lint`     | Check with Biome        |
| `bun run lint:fix` | Auto-fix with Biome     |
| `bun run format`   | Format with Biome       |
| `bun run typecheck`| Type-check with tsc     |

## CI

Runs on push/PR to `main`:

1. Install dependencies
2. Lint
3. Build

## License

[MIT](LICENSE)

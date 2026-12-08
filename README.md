# 02-my-dashboard

Dashboard con Pokédex, favoritos, contador y route handlers.

## Stack

- Next.js 16.2.9
- React 19.2.4
- TypeScript 5
- Tailwind CSS 4
- Redux Toolkit 2.12.0

## Arquitectura

- Datos de PokeAPI en Server Components; estado cliente en Redux (favoritos persistidos).

### Estructura

| Ruta | Contenido |
|---|---|
| `app/dashboard/` | Páginas (main, counter, pokemons, favorites, random) |
| `app/api/counter/` | Route handler |
| `app/store/` | Redux Toolkit, providers, middleware localStorage |
| `app/pokemons/ · app/shopping-cart/` | Módulos de feature |
| `app/components/` | Sidebar y widgets |

## Puesta en marcha

```bash
pnpm install
pnpm run dev
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `next dev` |
| `pnpm run build` | `next build` |
| `pnpm start` | `next start` |
| `pnpm run lint` | `eslint` |

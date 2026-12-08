# AGENTS.md — 02-my-dashboard

Dashboard con Pokédex, favoritos, contador y route handlers.

## Stack

- Next.js 16.2.9
- React 19.2.4
- TypeScript 5
- Tailwind CSS 4
- Redux Toolkit 2.12.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `next dev` |
| `pnpm run build` | `next build` |
| `pnpm start` | `next start` |
| `pnpm run lint` | `eslint` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/dashboard/` | Páginas (main, counter, pokemons, favorites, random) |
| `app/api/counter/` | Route handler |
| `app/store/` | Redux Toolkit, providers, middleware localStorage |
| `app/pokemons/ · app/shopping-cart/` | Módulos de feature |
| `app/components/` | Sidebar y widgets |

## Arquitectura

- Datos de PokeAPI en Server Components; estado cliente en Redux (favoritos persistidos).

## Convenciones

- App Router: carpetas = rutas (`page.tsx`, `layout.tsx`).
- Server Components por defecto; `"use client"` solo si hay estado/eventos.
- Tailwind 4.
- Cada módulo exporta por `index.ts`.

Más detalle en [README.md](./README.md).

<!-- docs:arquitectura -->

# AGENTS.md — 02-my-dashboard

Dashboard con Pokédex, favoritos, contador y route handlers.

## Stack

- Next.js 16.2.9
- React 19.2.4
- TypeScript 5
- Tailwind CSS 4
- Redux Toolkit 2.12.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `next dev` |
| `pnpm run build` | `next build` |
| `pnpm start` | `next start` |
| `pnpm run lint` | `eslint` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/dashboard/` | Páginas (main, counter, pokemons, favorites, random) |
| `app/api/counter/` | Route handler |
| `app/store/` | Redux Toolkit, providers, middleware localStorage |
| `app/pokemons/ · app/shopping-cart/` | Módulos de feature |
| `app/components/` | Sidebar y widgets |

## Arquitectura

- Datos de PokeAPI en Server Components; estado cliente en Redux (favoritos persistidos).

## Convenciones

- App Router: carpetas = rutas (`page.tsx`, `layout.tsx`).
- Server Components por defecto; `"use client"` solo si hay estado/eventos.
- Tailwind 4.
- Cada módulo exporta por `index.ts`.

Más detalle en [README.md](./README.md).

<h1 align="center">Restaurantto Web</h1>
<h3 align="center">Angular front end for a restaurant management and point-of-sale system</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/RxJS-B7178C?style=for-the-badge&logo=reactivex&logoColor=white" alt="RxJS" />
</p>

Web client for Restaurantto, a management system for restaurants and snack bars. It has a public home page and an admin area for staff, stock (ingredients, suppliers, data sheets) and cash control (expenses, revenues, finance groups). Demo: [restaurantto-pdv.vercel.app](https://restaurantto-pdv.vercel.app/).

The back end is [Restaurantto-Server](https://github.com/HenriqueCosta05/Restaurantto-Server).

**Status:** in development.

## How it works

![Views call domain use cases and an HTTP client that reaches Restaurantto Server with a JWT](.github/assets/app-layers.svg)

The code under `src/app` is split into `domain` (use cases, DTOs, validation), `infra` (HTTP and security), `presentation` (views), `security` (route guard and token interceptor) and `shared`.

## Running locally

Requires Node.js 22.22+, 24.15+ or 26+. Start [Restaurantto-Server](https://github.com/HenriqueCosta05/Restaurantto-Server) on port 8081 first; the API address is set in `src/app/shared/constants.ts`.

```bash
git clone https://github.com/HenriqueCosta05/Restaurantto-Web
cd Restaurantto-Web
npm install
npm run dev
```

The app runs on http://localhost:4200. Other scripts: `npm run build`, `npm run test:headless`, `npm run lint`.

## Planned

- Progressive Web App support
- Cypress end-to-end tests

Icons come from [Iconify](https://iconify.design).

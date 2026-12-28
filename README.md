# OverStreet — Tienda E-Commerce Full-Stack

Aplicación web e-commerce en producción desarrollada a medida con **Next.js 16**, **TypeScript**, **Prisma 7** y **PostgreSQL**, desplegada en **Vercel**.

**Demo en producción:** [overstreet-tienda.vercel.app](https://overstreet-tienda.vercel.app)

## Funcionalidades y Rutas

- **Catálogo y detalle de producto:** `/catalogo` y `/producto/[id]` con vistas optimizadas.
- **Panel de administración:** `/admin` protegido mediante autenticación (Clerk) con soporte de subida de imágenes hacia **Vercel Blob** (`/api/upload`) y conversión de formato HEIC (`heic2any`).
- **Páginas institucionales:** inicio (`/`), `/sobre-mi` y `/contacto`.

## Stack Técnico

| Capa | Tecnologías |
|---|---|
| Frontend & SSR | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Backend & Datos | Server Actions, Route Handlers (`/api/upload`), Prisma 7 (`@prisma/adapter-pg`), PostgreSQL |
| Autenticación | Clerk (`@clerk/nextjs`, `@clerk/localizations`) |
| Almacenamiento de medios | Vercel Blob (`@vercel/blob`), `heic2any` |
| Despliegue | Vercel |

## Ejecución Local

Requiere **Node.js 20+** y una base de datos **PostgreSQL**.

```bash
npm install
```

Definir las variables de entorno requeridas (incluyendo `DATABASE_URL` y las credenciales de Clerk / Vercel Blob) en `.env` y ejecutar:

```bash
npm run dev
```

Abrir `http://localhost:3000`.

### Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo |
| `npm run build` | Ejecuta `prisma generate && next build` |
| `npm run start` | Inicia la aplicación compilada en producción |
| `npm run lint` | Ejecuta ESLint |

<details>
<summary>🇬🇧 English Summary</summary>

Production full-stack e-commerce web application built for a client and deployed at [overstreet-tienda.vercel.app](https://overstreet-tienda.vercel.app).

- **Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Prisma 7, PostgreSQL, Clerk authentication (localized), Vercel Blob media storage with HEIC conversion (`heic2any`), deployed on Vercel.
- **Routes:** Public catalog (`/catalogo`, `/producto/[id]`), institutional pages (`/sobre-mi`, `/contacto`), protected admin dashboard (`/admin`), and upload API route (`/api/upload`).

</details>

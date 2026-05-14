# Campus Emprende Frontend

Aplicacion SPA de Campus Emprende construida con React y Vite. Consume la API REST del backend Spring Boot mediante un cliente Axios centralizado.

## Stack

- React 19
- Vite 8
- Redux Toolkit
- React Router DOM
- Axios
- Tailwind CSS
- shadcn/ui
- Radix UI
- Vitest + Testing Library
- pnpm 10.22.0

## Configuracion local

Crear `campus-emprende-frontend/.env` desde `.env.example`:

```env
VITE_API_BASE_URL=http://localhost:8080
VITE_CLOUDINARY_CLOUD_NAME=change-me
VITE_CLOUDINARY_UPLOAD_PRESET=change-me
```

Instalar dependencias y levantar el servidor:

```powershell
corepack prepare pnpm@10.22.0 --activate
corepack pnpm install
corepack pnpm dev
```

## Scripts reales

- `corepack pnpm dev`
- `corepack pnpm build`
- `corepack pnpm lint`
- `corepack pnpm preview`
- `corepack pnpm test`
- `corepack pnpm test:watch`
- `corepack pnpm test:coverage`

## Validacion

```powershell
corepack pnpm install --frozen-lockfile
corepack pnpm lint
corepack pnpm build
corepack pnpm test
```

Estado conocido de esta rama:
- `lint`: 0 errores y 28 warnings heredados.
- `build`: OK.
- `test`: 8 tests OK.

## Cliente API

El acceso HTTP esta centralizado en `src/api/client.js`.

Responsabilidades principales:
- leer `VITE_API_BASE_URL`;
- adjuntar JWT desde `localStorage` cuando corresponde;
- permitir `skipAuth` para endpoints publicos;
- entregar mensajes de error reutilizables mediante `getApiErrorMessage`.

La carga de imagenes usa variables `VITE_CLOUDINARY_CLOUD_NAME` y `VITE_CLOUDINARY_UPLOAD_PRESET`. No se deben versionar credenciales privadas ni presets sensibles.

## Alcance

El frontend tiene pantallas para autenticacion, dashboard, perfil, servicios, solicitudes, reviews, comentarios, reportes y administracion. Los modulos de solicitudes, reportes y administracion se mantienen como parciales segun el estado funcional del MVP.

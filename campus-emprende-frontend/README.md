# Campus Emprende Frontend

SPA en React y Vite para Campus Emprende. Consume la API REST del backend mediante un cliente Axios centralizado en `src/api/client.js`.

## Stack

- React 19
- Vite 8
- pnpm 10.22.0
- Redux Toolkit
- Axios
- Tailwind CSS
- Vitest

## Variables de entorno

Crear `campus-emprende-frontend/.env` desde `.env.example`:

```env
VITE_API_BASE_URL=http://localhost:8080
VITE_CLOUDINARY_CLOUD_NAME=change-me
VITE_CLOUDINARY_UPLOAD_PRESET=change-me
```

Cloudinary se resuelve por variables `VITE_`; no se deben versionar credenciales privadas.

## Comandos

```powershell
corepack prepare pnpm@10.22.0 --activate
corepack pnpm install
corepack pnpm dev
corepack pnpm lint
corepack pnpm build
corepack pnpm test
```

## Validación

- `lint`: 0 errores / 28 warnings heredados.
- `build`: OK.
- `test`: 8 tests OK.

## Notas

- El acceso HTTP está centralizado en `src/api/client.js`.
- El frontend cubre autenticación, perfil, servicios, solicitudes, reviews, comentarios, reportes y administración.
- Solicitudes, reportes y administración siguen marcados como parciales.

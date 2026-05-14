# README Producto

## Backend

Ruta: `../../Campus-Emprende/`

Comandos:

```powershell
cd Campus-Emprende
.\mvnw.cmd test
.\mvnw.cmd clean verify
```

## Frontend

Ruta: `../../campus-emprende-frontend/`

Comandos:

```powershell
cd campus-emprende-frontend
corepack prepare pnpm@10.22.0 --activate
corepack pnpm install --frozen-lockfile
corepack pnpm lint
corepack pnpm build
corepack pnpm test
```

## Workflows

Ruta: `../../.github/workflows/ci.yml`

## Configuracion segura

- `../../Campus-Emprende/src/main/resources/application-example.yaml`
- `../../campus-emprende-frontend/.env.example`

## Scripts y respaldo

Procedimientos historicos EV2:
- `../../evidence/ev2/Entrega_EV2_TPY1101_Grupo8/Producto/Scripts_BD/backup_postgresql.md`
- `../../evidence/ev2/Entrega_EV2_TPY1101_Grupo8/Producto/Scripts_BD/restore_testing.md`
- `../../evidence/ev2/Entrega_EV2_TPY1101_Grupo8/Producto/Scripts_BD/datos_prueba.sql`

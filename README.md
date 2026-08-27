# GestorPro - Cloudflare Pages + D1

Proyecto preparado para funcionar completamente en Cloudflare usando:
- Cloudflare Pages para el HTML.
- Pages Functions para `/api/*`.
- Cloudflare D1 como base de datos.
- `localStorage` solamente como cache offline del navegador.

## 1. Requisitos
Instala Node.js 18 o superior y, dentro de esta carpeta:

```bash
npm install
npx wrangler login
```

## 2. Crear la base de datos D1 en la UE

```bash
npm run db:create
```

Cloudflare mostrara un `database_id`. Copialo y sustituye:

`REEMPLAZA_AQUI_EL_DATABASE_ID`

en `wrangler.toml`.

## 3. Crear las tablas

```bash
npm run db:schema
```

## 4. Probar localmente

```bash
npm run dev
```

## 5. Publicar

```bash
npm run deploy
```

La primera vez Wrangler creara/solicitara el proyecto Pages. Para despliegues con Functions se recomienda Wrangler o conectar un repositorio Git.

## Alternativa desde el panel de Cloudflare
Si creas el proyecto Pages desde GitHub/GitLab, configura un binding D1 llamado exactamente `DB` en:
Workers & Pages -> tu proyecto -> Settings -> Bindings -> D1 database bindings.
Despues vuelve a desplegar.

## API incluida
- `GET /api/state`
- `PUT /api/state`
- `POST /api/tasks`
- `DELETE /api/tasks/:id`
- `POST /api/logs`
- `DELETE /api/logs/:id`
- `PUT /api/workers`
- `PUT /api/settings`
- `POST /api/production/import`
- `GET /api/production/export`

## Importante
No hay credenciales de D1 dentro del HTML. El navegador solo llama a `/api/*`; el binding `DB` existe exclusivamente del lado de Cloudflare Functions.

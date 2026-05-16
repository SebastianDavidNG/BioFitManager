# BioFit Manager

Plataforma de gestión integral para centros fitness en **Colombia**: operativa, finanzas, acceso y experiencia del socio, con foco en **Wompi**, automatización de cobros y escalado multisede.

La visión funcional y los módulos están descritos en [`contexto_biofit_manager.md`](./contexto_biofit_manager.md).

## Stack previsto

| Capa | Tecnología |
|------|------------|
| Panel administrativo | **Next.js** (App Router) |
| Backend, auth y datos en tiempo real | **Supabase** (Postgres, Auth, RLS) |
| App de marca blanca (socio) | **Expo** (React Native, iOS/Android) |
| Pagos | **Wompi** (Colombia; webhooks y cargos recurrentes en roadmap) |

Se recomienda organizar el código en **monorepo** (por ejemplo **pnpm** + **Turborepo**) para compartir tipos y reglas de negocio entre dashboard y app.

## Estructura del repositorio

```
apps/
  web/       # Dashboard Next.js
  mobile/    # App Expo (socio)
supabase/    # Migraciones SQL y configuración local (Supabase CLI), cuando se añadan
contexto_biofit_manager.md
```

## Requisitos

- **Node.js** LTS (20 o superior recomendado)
- **pnpm** (`npm install -g pnpm`) si usas lockfile pnpm en la raíz
- Cuenta **Supabase** y proyecto creado cuando conectes auth y base de datos
- **Expo Go** o entornos nativos para probar la app móvil

## Instalación y desarrollo

### Dashboard web (`apps/web`)

```bash
cd apps/web
pnpm install
pnpm dev
```

Abre [http://localhost:3000](http://localhost:3000).

```bash
pnpm build    # compilación de producción
pnpm start    # sirve el build
pnpm lint     # ESLint (Next.js). Si falla con “Invalid project directory”, ejecuta desde `apps/web` y revisa que el script sea exactamente `next lint`.
```

### App móvil (`apps/mobile`)

```bash
cd apps/mobile
pnpm install
pnpm start    # Expo dev server
```

Atajos: `pnpm ios`, `pnpm android`, `pnpm web` (según los scripts definidos en `apps/mobile/package.json`).

## Variables de entorno (web)

Crea `apps/web/.env.local` (no commitear secretos):

| Variable | Uso |
|----------|-----|
| `NEXT_PUBLIC_SUPABASE_URL` | URL del proyecto Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Clave anónima (cliente) |
| `WOMPI_PUBLIC_KEY` / `WOMPI_PRIVATE_KEY` | Integración checkout/API (cuando se implemente) |
| `WOMPI_WEBHOOK_SECRET` | Validación de webhooks entrantes |

En mobile, suele usarse la misma URL y anon key vía variables de entorno de Expo (`EXPO_PUBLIC_…`).

## Supabase

1. Crea un proyecto en el [dashboard de Supabase](https://supabase.com/dashboard).
2. Aplica migraciones desde `supabase/migrations` con la CLI (`supabase db push` / enlaces del proyecto) o desde el editor SQL.
3. Configura **Row Level Security (RLS)** y políticas por organización (multitenancy) según el modelo de datos del producto.

## MVP sugerido (Fase 1)

1. **Dashboard**: KPIs básicos (ingresos, asistencia, retención).
2. **Socios y onboarding**: alta de cliente y contrato / firma.
3. **Pagos y membresías**: planes, cobros y Wompi en v1.
4. **Acceso**: validación de membresía (QR o búsqueda).
5. **App socio**: inicio, estado de membresía, pagos y perfil.

## Licencia y producto

Uso interno / según defina el propietario del repositorio. Para decisiones de producto y alcance, priorizar [`contexto_biofit_manager.md`](./contexto_biofit_manager.md).

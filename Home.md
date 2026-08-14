<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Market Navigator AI — Wiki</h1>
<p>Plataforma académica de simulación (backtesting) de estrategias de trading sobre el S&amp;P 500, con explicación de decisiones asistida por IA.</p>
<blockquote>
<p>El backlog de historias de usuario, épicas, prioridades y estimaciones vive en <strong>GitHub Projects</strong>. Esta wiki documenta todo lo que el backlog no cubre: visión del producto, arquitectura, stack, convenciones de desarrollo y glosario del dominio.</p>
</blockquote>
<h2>Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#visi%C3%B3n-general-del-producto">Visión general del producto</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#arquitectura">Arquitectura</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#stack-tecnol%C3%B3gico">Stack tecnológico</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#estructura-del-repositorio">Estructura del repositorio</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#puesta-en-marcha-local">Puesta en marcha local</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#variables-de-entorno">Variables de entorno</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#modelo-de-datos-supabase">Modelo de datos (Supabase)</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#convenciones-de-desarrollo">Convenciones de desarrollo</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#flujo-de-git-y-ramas">Flujo de Git y ramas</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#glosario-del-dominio">Glosario del dominio</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#alcance-y-limitaciones-del-mvp">Alcance y limitaciones del MVP</a></li>
<li><a href="https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#enlaces-relacionados">Enlaces relacionados</a></li>
</ul>
<hr>
<h2>Visión general del producto</h2>
<p>Market Navigator AI permite a un estudiante configurar y ejecutar un backtest de una estrategia de trading predefinida sobre datos históricos del S&amp;P 500, con control de riesgo (stop-loss, tamaño de posición, drawdown), y luego revisar los resultados mediante métricas estándar, comparación contra buy &amp; hold, y explicaciones en lenguaje natural generadas por un LLM sobre por qué el motor tomó cada decisión (BUY / SELL / HOLD).</p>
<p>No es una plataforma de trading real: ninguna operación mueve dinero real ni se conecta a un bróker. Es una herramienta educativa para entender cómo se comportan estrategias sistemáticas frente a datos históricos reales.</p>
<h2>Arquitectura</h2>
<pre><code>┌─────────────┐      HTTPS/REST      ┌──────────────┐      SQL/RPC     ┌───────────┐
│   Angular   │ ───────────────────► │   FastAPI    │ ───────────────► │ Supabase  │
│  (frontend) │ ◄─────────────────── │   (backend)  │ ◄─────────────── │ (Postgres)│
└─────────────┘                      └──────┬───────┘                  └───────────┘
                                             │
                                             ▼
                                      ┌──────────────┐
                                      │  Proveedor   │
                                      │  LLM (US-20) │
                                      └──────────────┘
</code></pre>
<ul>
<li><strong>Angular</strong> consume la API de FastAPI vía HTTP; no habla directo con Supabase.</li>
<li><strong>FastAPI</strong> concentra toda la lógica de negocio: autenticación, motor de simulación, risk manager, cálculo de métricas y orquestación de la explicación por IA.</li>
<li><strong>Supabase</strong> se usa como base de datos Postgres + autenticación. Row Level Security (RLS) restringe cada tabla a su propio <code>user_id</code> donde aplica.</li>
<li>El <strong>motor de simulación</strong> (épica 4) es un módulo interno del backend, no un servicio separado, al menos durante el MVP.</li>
</ul>
<h2>Stack tecnológico</h2>

Capa | Tecnología
-- | --
Frontend | Angular
Backend | FastAPI (Python)
Base de datos / Auth | Supabase (Postgres)
Gráficas | por definir en US-15 (candidatas: Chart.js, ngx-charts)
Indicadores técnicos | por definir en US-19 (candidata: pandas-ta / TA-Lib)
Explicación por IA | modelo LLM vía API (proveedor por definir en US-20)
Datos históricos | Yahoo Finance (yfinance) para carga inicial del S&P 500


<h2>Alcance y limitaciones del MVP</h2>
<ul>
<li>Un solo activo disponible: <strong>S&amp;P 500</strong>.</li>
<li>Estrategias predefinidas únicamente; la personalización de estrategias (US-21) queda fuera del MVP.</li>
<li>No hay modo guiado ni asistencia avanzada más allá de la explicación puntual de decisiones (US-22 fuera del MVP).</li>
<li>Ninguna operación es real ni se ejecuta contra un bróker.</li>
<li>Las explicaciones de IA (US-20) son interpretativas y <strong>no constituyen asesoría financiera ni garantía de rentabilidad</strong>.</li>
</ul>
<h2>Enlaces relacionados</h2>
<ul>
<li>Backlog completo (épicas e historias): ver GitHub Projects del repositorio.</li>
<li>Documento fuente del backlog: <code>Market Navigator AI — Backlog (22 historias por épicas)</code>.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Market Navigator AI — Wiki

Plataforma académica de simulación (backtesting) de estrategias de trading sobre el S&P 500, con explicación de decisiones asistida por IA.

> El backlog de historias de usuario, épicas, prioridades y estimaciones vive en **GitHub Projects**. Esta wiki documenta todo lo que el backlog no cubre: visión del producto, arquitectura, stack, convenciones de desarrollo y glosario del dominio.

## Índice

- [[Visión general del producto](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#visi%C3%B3n-general-del-producto)](#visión-general-del-producto)
- [[Arquitectura](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#arquitectura)](#arquitectura)
- [[Stack tecnológico](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#stack-tecnol%C3%B3gico)](#stack-tecnológico)
- [[Estructura del repositorio](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#estructura-del-repositorio)](#estructura-del-repositorio)
- [[Puesta en marcha local](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#puesta-en-marcha-local)](#puesta-en-marcha-local)
- [[Variables de entorno](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#variables-de-entorno)](#variables-de-entorno)
- [[Modelo de datos (Supabase)](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#modelo-de-datos-supabase)](#modelo-de-datos-supabase)
- [[Convenciones de desarrollo](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#convenciones-de-desarrollo)](#convenciones-de-desarrollo)
- [[Flujo de Git y ramas](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#flujo-de-git-y-ramas)](#flujo-de-git-y-ramas)
- [[Glosario del dominio](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#glosario-del-dominio)](#glosario-del-dominio)
- [[Alcance y limitaciones del MVP](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#alcance-y-limitaciones-del-mvp)](#alcance-y-limitaciones-del-mvp)
- [[Enlaces relacionados](https://claude.ai/chat/2398361b-7dde-48bb-98b4-3d04d4440865#enlaces-relacionados)](#enlaces-relacionados)

---

## Visión general del producto

Market Navigator AI permite a un estudiante configurar y ejecutar un backtest de una estrategia de trading predefinida sobre datos históricos del S&P 500, con control de riesgo (stop-loss, tamaño de posición, drawdown), y luego revisar los resultados mediante métricas estándar, comparación contra buy & hold, y explicaciones en lenguaje natural generadas por un LLM sobre por qué el motor tomó cada decisión (BUY / SELL / HOLD).

No es una plataforma de trading real: ninguna operación mueve dinero real ni se conecta a un bróker. Es una herramienta educativa para entender cómo se comportan estrategias sistemáticas frente a datos históricos reales.

## Arquitectura

```
┌─────────────┐      HTTPS/REST      ┌──────────────┐      SQL/RPC     ┌───────────┐
│   Angular   │ ───────────────────► │   FastAPI    │ ───────────────► │ Supabase  │
│  (frontend) │ ◄─────────────────── │   (backend)  │ ◄─────────────── │ (Postgres)│
└─────────────┘                      └──────┬───────┘                  └───────────┘
                                             │
                                             ▼
                                      ┌──────────────┐
                                      │  Proveedor   │
                                      │  LLM (US-20) │
                                      └──────────────┘
```

- **Angular** consume la API de FastAPI vía HTTP; no habla directo con Supabase.
- **FastAPI** concentra toda la lógica de negocio: autenticación, motor de simulación, risk manager, cálculo de métricas y orquestación de la explicación por IA.
- **Supabase** se usa como base de datos Postgres + autenticación. Row Level Security (RLS) restringe cada tabla a su propio `user_id` donde aplica.
- El **motor de simulación** (épica 4) es un módulo interno del backend, no un servicio separado, al menos durante el MVP.

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | Angular |
| Backend | FastAPI (Python) |
| Base de datos / Auth | Supabase (Postgres) |
| Gráficas | por definir en US-15 (candidatas: Chart.js, ngx-charts) |
| Indicadores técnicos | por definir en US-19 (candidata: pandas-ta / TA-Lib) |
| Explicación por IA | modelo LLM vía API (proveedor por definir en US-20) |
| Datos históricos | Yahoo Finance (`yfinance`) para carga inicial del S&P 500 |

## Estructura del repositorio

> Ajustar esta sección a medida que el proyecto crezca; es la referencia de "dónde va cada cosa".

```
/backend
  /app
    /api          # routers de FastAPI por dominio (auth, simulation-config, etc.)
    /models        # modelos Pydantic
    /services       # lógica de negocio (risk manager, engine, metrics)
    /db             # cliente Supabase, queries
  requirements.txt
/frontend
  /src
    /app
      /auth
      /simulation
      /results
  angular.json
/scripts
  load_sp500_data.py   # loader de datos históricos
```

## Puesta en marcha local

1. Clonar el repositorio.
2. Backend:
   ```bash
   cd backend
   python -m venv venv && source venv/bin/activate
   pip install -r requirements.txt
   uvicorn app.main:app --reload
   ```
3. Frontend:
   ```bash
   cd frontend
   npm install
   ng serve
   ```
4. Cargar datos históricos (una sola vez, o cuando se quiera refrescar):
   ```bash
   python scripts/load_sp500_data.py
   ```

## Variables de entorno

| Variable | Dónde | Descripción |
|---|---|---|
| `SUPABASE_URL` | backend | URL del proyecto Supabase |
| `SUPABASE_ANON_KEY` | backend/frontend | Key pública, respeta RLS |
| `SUPABASE_SERVICE_ROLE_KEY` | backend (scripts internos) | Key con privilegios completos; nunca exponer al frontend |
| `LLM_API_KEY` | backend | Credencial del proveedor de IA usado en US-20 |

> No commitear ningún `.env`. Mantener un `.env.example` sin valores reales como referencia.

## Modelo de datos (Supabase)

Tablas principales identificadas hasta ahora (se irán agregando conforme avancen las épicas):

- `auth.users` — gestionada por Supabase Auth (US-01, US-02).
- `simulation_configs` — configuración de activo/período/capital/estrategia/riesgo (US-03 a US-06).
- `market_data` — OHLCV histórico por activo (soporte para US-08).
- `simulations` — instancias de simulación, su estado y resultado (US-07).
- `decisions` — decisiones BUY/SELL/HOLD con contexto técnico (US-09, US-11).
- `trades` — operaciones simuladas ejecutadas (US-10).
- `signals` — señales técnicas detectadas (US-19).

> Este resumen es funcional, no el esquema definitivo. El esquema exacto vive en las migraciones de Supabase, no en la wiki, para evitar que se desactualice.

## Convenciones de desarrollo

- **Naming de branches:** `feature/US-XX-descripcion-corta` (ej. `feature/US-03-config-activo-periodo`).
- **Commits:** mensajes en español, imperativo, referenciando la US cuando aplique (ej. `US-03: agrega validación de rango de fechas`).
- **Pull Requests:** deben enlazar la Issue/US correspondiente en GitHub Projects y mover la tarjeta a "En revisión".
- **Backend:** un router por dominio bajo `/app/api`, validaciones en modelos Pydantic, lógica de negocio en `/services`, nunca en los routers.
- **Frontend:** un módulo Angular por dominio funcional, alineado a las épicas del backlog.
- **Tests:** cada US debe llegar a "Hecho" con al menos las pruebas descritas en su sección de tareas/subtareas del backlog.

## Flujo de Git y ramas

```
main        ← siempre desplegable
  └── develop (opcional, si el equipo lo necesita)
        └── feature/US-XX-...
```

- Nunca commitear directo a `main`.
- Cada feature branch corresponde a una única US o a un grupo pequeño de tareas de una misma US.
- Squash merge recomendado para mantener el historial de `main` limpio y trazable por US.

## Glosario del dominio

| Término | Significado |
|---|---|
| **Backtest** | Simulación de una estrategia sobre datos históricos, sin dinero real. |
| **Drawdown** | Caída porcentual del capital desde su máximo histórico hasta un mínimo posterior. |
| **Stop-loss** | Nivel de pérdida a partir del cual se cierra automáticamente una posición. |
| **Position sizing** | Tamaño máximo permitido de una posición respecto al capital total. |
| **Sharpe ratio** | Métrica de rendimiento ajustado por riesgo (retorno / volatilidad). |
| **Win rate** | Porcentaje de operaciones cerradas con ganancia. |
| **Profit factor** | Relación entre ganancias totales y pérdidas totales. |
| **Buy & hold** | Estrategia de referencia (benchmark): comprar al inicio y mantener hasta el final del período. |
| **Equity curve** | Serie temporal del valor total del portafolio a lo largo de la simulación. |
| **OHLCV** | Open, High, Low, Close, Volume — formato estándar de datos de mercado. |

## Alcance y limitaciones del MVP

- Un solo activo disponible: **S&P 500**.
- Estrategias predefinidas únicamente; la personalización de estrategias (US-21) queda fuera del MVP.
- No hay modo guiado ni asistencia avanzada más allá de la explicación puntual de decisiones (US-22 fuera del MVP).
- Ninguna operación es real ni se ejecuta contra un bróker.
- Las explicaciones de IA (US-20) son interpretativas y **no constituyen asesoría financiera ni garantía de rentabilidad**.

## Enlaces relacionados

- Backlog completo (épicas e historias): ver GitHub Projects del repositorio.
- Documento fuente del backlog: `Market Navigator AI — Backlog (22 historias por épicas)`.

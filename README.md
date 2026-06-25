# 🛡️ AdSpend Smart Guard

### Optimizador de Pauta Publicitaria y Presupuesto en Vivo

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Viz-3F4F75?logo=plotly)
![API](https://img.shields.io/badge/API-ArgentinaDatos-00C2A8)
![Status](https://img.shields.io/badge/Status-Portfolio%20Project-success)

> Sistema de monitoreo y decisión automática que detecta cuándo una campaña de Meta/Google Ads empieza a "quemar" presupuesto sin generar ventas — y actúa antes de que el daño sea grande.

---

## 🎯 El problema

Las agencias de marketing digital que gestionan presupuestos de Meta Ads y Google Ads conviven con un riesgo silencioso: una campaña puede empezar a quemar presupuesto con un **Costo Por Clic (CPC) anómalo** —por una falla del algoritmo de puja, un competidor agresivo, o una caída de calidad del anuncio— y nadie lo nota hasta que ya se gastaron cientos de dólares sin retorno.

Revisar manualmente decenas de cuentas cada pocas horas **no escala**. **AdSpend Smart Guard** automatiza esa vigilancia.

## ⚙️ Qué hace

1. **Monitorea** el rendimiento de campañas activas en ventanas de 30 minutos (impresiones, clics, CPC, conversiones, gasto).
2. **Detecta anomalías** con una prueba estadística real: compara el CPC reciente contra el histórico de la propia campaña, y usa una distribución binomial para evaluar si "0 conversiones" es sorprendente dado el CVR histórico — evitando falsos positivos por simple ruido de muestra chica.
3. **Decide y actúa**: genera la orden de pausar la campaña defectuosa o reasignar su presupuesto a una campaña sana, con el payload listo para un `POST` real a la API de la plataforma de anuncios.
4. **Alerta en tiempo real** vía Telegram y Discord.
5. **Incorpora contexto macro argentino**: la cotización del dólar blue (vía [ArgentinaDatos API](https://argentinadatos.com/)), porque una agencia que cobra en pesos y paga pauta en USD necesita saber si su presupuesto real se está encareciendo por el tipo de cambio, no solo por el algoritmo.

## 🌐 API pública utilizada

**[ArgentinaDatos API](https://argentinadatos.com/)** — gratuita, sin API key, sin registro.

```
GET https://api.argentinadatos.com/v1/cotizaciones/dolares/blue
```

> ⚠️ **Nota metodológica:** las APIs oficiales de Meta Marketing API y Google Ads API requieren cuentas de anunciante aprobadas y revisión de OAuth — no existe un sandbox público y abierto sin esos requisitos. Por eso el motor de detección y decisión se valida con un generador de campañas simuladas **calibrado contra benchmarks reales de la industria** (WordStream Google Ads Benchmarks 2026). La lógica de detección, decisión y alertas es exactamente la misma que se conectaría a una cuenta real — solo cambia la capa de ingesta de datos (ver sección 10 del notebook).

## 📊 Benchmarks reales usados para calibrar la simulación

| Industria | CPC promedio (USD) | CTR promedio | Fuente |
|---|---|---|---|
| Promedio cross-industria | \$5.42 | 6.64% | WordStream 2026 |
| E-commerce | \$1.16 – \$2.61 | ~4.10% | WordStream 2026 |
| Legal / Servicios profesionales | \$6.75 – \$8.58 | ~4.24% | WordStream 2026 |
| Arte & Entretenimiento | \$1.16 – \$1.63 | ~13.10% | WordStream 2026 |
| Viajes / Turismo | \$2.96 – \$4.20 | ~4.68% | WordStream 2026 |

## 🧮 El detector de anomalías, en una frase

> El guardián no alerta solo porque una campaña no convirtió nada en 2 horas — eso puede ser pura casualidad con poco tráfico. Alerta cuando el **CPC sube fuerte sobre el histórico** *y*, con el volumen de clics que tuvo, **no convertir nada es estadísticamente sorprendente** dado el ritmo de conversión normal de esa campaña.

Esto evita el error más común de un sistema de alertas simplista: gatillar falsos positivos en cuentas sanas que simplemente tuvieron mala suerte en una ventana corta.

## 🏗️ Stack técnico

- **Python** (pandas, numpy) — procesamiento y simulación de métricas
- **Plotly** — dashboards interactivos (series de tiempo, comparaciones, scatter de eficiencia)
- **Requests** — consumo de API pública (con fallback automático si la API no responde)
- **Google Colab** — entorno de ejecución, sin dependencias pagas

## 📂 Estructura del repositorio

```
adspend-smart-guard/
├── AdSpend_Smart_Guard.ipynb     # Notebook principal (Google Colab)
├── README.md
└── outputs/                      # CSVs exportados (generados al correr el notebook)
    ├── adspend_metricas_ventanas.csv
    ├── adspend_evaluacion_campanas.csv
    ├── adspend_ordenes_automaticas.csv
    └── adspend_dolar_blue.csv
```

## 🚀 Cómo correrlo

1. Abrí `AdSpend_Smart_Guard.ipynb` en [Google Colab](https://colab.research.google.com/).
2. Ejecutá todas las celdas (`Entorno de ejecución → Ejecutar todas`).
3. No necesitás ninguna API key — la API de ArgentinaDatos es pública y abierta.
4. (Opcional) completá `TELEGRAM_TOKEN` y `DISCORD_WEBHOOK_URL` en la sección 6 si querés alertas reales en tus propios canales.

## 💼 Idea de negocio: micro-SaaS "Guardián de Presupuesto"

- **Modelo 1 — Comisión por ahorro:** el cliente paga un % del presupuesto que el sistema le evitó desperdiciar ese mes.
- **Modelo 2 — Suscripción fija:** mantenimiento 24/7 de campañas optimizadas, facturado por cuenta publicitaria conectada.
- **Mercado objetivo:** agencias de performance marketing en Argentina y LATAM que gestionan múltiples cuentas de clientes y no tienen un analista dedicado a vigilar el gasto en tiempo real.

## 🔌 Roadmap hacia producción

- [ ] Reemplazar el generador sintético por la ingesta real vía Meta Marketing API / Google Ads API.
- [ ] Persistir histórico en Postgres/BigQuery en vez de recalcular en memoria.
- [ ] Mover el ciclo de monitoreo a un cron job (Cloud Functions / Airflow).
- [ ] Autenticación multi-cliente para agencias con múltiples cuentas.

---

### 🔗 Proyectos relacionados de este portfolio
- [Smart Delivery Insights](#) — optimización de rutas de última milla con Google OR-Tools
- [Dynamic Pricing SaaS](#) — monitoreo de precios de competencia con alertas automáticas

---

*Proyecto de portfolio de Data Analytics — construido con datos públicos y benchmarks reales de la industria. Para feedback o colaboración, contactame por [https://www.linkedin.com/in/davidardizzonedev/](#).*

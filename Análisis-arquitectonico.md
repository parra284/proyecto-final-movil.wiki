# InBio — Especificación (versión simple para GitHub)

> **Objetivo:** Centralizar **todas** las facturas (electrónicas y físicas) en una sola app, reducir el uso de **papel térmico**, ayudar a organizar **finanzas personales**, y ofrecer **predicciones**, **recordatorios** y **recompensas verdes**.  
> **IA:** `OPECITO` analiza tus facturas y da tips de ahorro.

---

## ✅ Success Criteria (cómo sabremos que vamos bien)

- **Meta principal (NSM):** ≥ **85%** de compras registradas como **e-factura** en InBio por usuario/mes y **–70%** de papel térmico en 90 días.
- **Onboarding rápido:** 8/10 completan registro en **< 1 min** escaneando **1 QR**.
- **Ingesta automática:** 9/10 e-facturas llegan y quedan listas en **< 10 s (P95)**.
- **OCR de físicas:** lectura de campos clave (fecha, NIT, total, IVA) en **~8 s (P95)**; alto recall.
- **Clasificación:** **≥ 90%** de acierto en categoría primaria (comida, transporte, moda…).
- **Predicciones:** error bajo (MAPE **≤ 15%**) en horizonte de 4 semanas para top-categorías.
- **Recordatorios efectivos:** **≥ 30%** de pagos programados se realizan **antes** del vencimiento.
- **Gamificación:** **≥ 40%** de usuarios activos usan y canjean puntos semanalmente.
- **Fiabilidad:** disponibilidad **≥ 99.5%**; APIs lectura **P95 < 300 ms**.

---

## 👤 User Stories (lo que el usuario quiere hacer)

### MVP (prioridad)
1. **Onboarding por QR:** escanear un QR para registrarme sin formularios largos.  
2. **Auto-centralización:** que mis **e-facturas** se guarden solas y por **categoría/período**.  
3. **Escaneo de físicas:** fotografiar factura física para digitalizar (no da puntos; solo análisis).  
4. **Tablero financiero:** ver **gasto por categoría/comercio**, tendencias y comparativos.  
5. **Predicción de gastos:** ver una **proyección** de gasto por categoría para el próximo mes.  
6. **Recordatorios:** configurar **avisos de pagos** (luz, arriendo, tarjeta).  
7. **Puntos verdes proporcionales:** ganar **puntos según el monto** de e-facturas.  
8. **OPECITO (IA):** recibir **tips de ahorro** y **alertas** de gastos inusuales.  
9. **Exportación fiscal:** descargar datos para **declaración de renta** (CSV/Excel/PDF).

### Post-MVP
- Conectar **correo** para que las e-facturas lleguen solas (forwarding/alias).  
- Corregir categorías y que la app **aprenda** (feedback loop).  
- Ver **impacto ambiental** (papel/CO₂ evitado).  
- Compartir acceso de **solo lectura** con contador.

### Admin/Partners
- Comercios emiten **QR estándar** para alta rápida de e-facturas.  
- Admin ve **métricas** de ingesta, precisión, uptime y colas (OCR/ML).

---

## 📋 Requirements (lo que la app debe tener)

### Funcionales
- **Autenticación:** email + OTP; social opcional.  
- **Lector QR:** para onboarding y para agregar facturas.  
- **Ingesta multipropósito:**  
  - Reenvío por **correo** (alias `@inbio.app`).  
  - Carga manual **PDF/imagen/XML**.  
  - **QR** del comercio.  
- **OCR/Parsing:** extraer fecha, emisor/NIT, subtotal, IVA, total, método de pago, categoría sugerida.  
- **Clasificación automática:** etiqueta primaria/ secundaria; corrección manual que entrena el modelo.  
- **OPECITO (IA):** chat contextual (gasto, objetivos, anomalías) en lenguaje simple.  
- **Dashboard & Analytics:** categorías, comercios, tendencias, presupuestos, proyecciones.  
- **Recordatorios:** push/email, horarios silenciosos, frecuencia configurable.  
- **Gamificación verde:** puntos por **monto** (no por cantidad), niveles y catálogo de canjes.  
- **Exportación:** CSV/Excel/PDF con filtros por período/categoría.  
- **Compartición:** roles (propietario/solo lectura), revocación.

### No funcionales
- **Rendimiento:** APIs lectura **P95 < 300 ms**; OCR+parse **P95 < 8 s**.  
- **Seguridad/Privacidad:** cifrado en tránsito y reposo; consentimiento explícito; descarga/borrado de datos; auditoría.  
- **Disponibilidad:** **≥ 99.5%**; backups automáticos; RPO ≤ 15 min / RTO ≤ 1 h.  
- **Accesibilidad:** contraste AA, textos ajustables, lector de pantalla, gestos simples.  
- **Offline básico:** cola local de escaneos/ediciones y sincronización al reconectar.  
- **Observabilidad:** métricas (ingesta, precisión, SLA), logs y alertas.

---

## ⏳ Constraints (límites)

- **Tiempo:** MVP en **~14 días** (2 sprints).  
- **Tecnología sugerida:**  
  - **App:** Expo + React Native (TS), Expo Router, cámara/QR.  
  - **Backend:** Node/TS (Nest/Fastify) o **BaaS** (Supabase/Firebase) + funciones serverless.  
  - **OCR:** Tesseract mejorado / Vision API; **colas** (BullMQ/Cloud Tasks).  
  - **ML:** modelo ligero + reglas; features por usuario en Postgres (JSONB).  
- **Costo:** priorizar **PaaS/BaaS** de bajo costo y escalado automático.  
- **Alcance inicial:** foco en **facturas** y **predicciones** (sin bancos al inicio).  
- **Cumplimiento:** Términos/Privacidad claros; consentimiento granular; retención mínima de PII.

---

## ⚠️ Risks (riesgos + mitigación)

| Riesgo | Mitigación |
|---|---|
| Fricción en registro | Onboarding por **QR**, tutorial de 20 s, datos demo opcionales |
| OCR/ML impreciso | Reglas + modelo, verificación opcional, corrección simple que **entrena** |
| Expectativas altas de IA | “Scope guardrails” en OPECITO, mensajes claros de **qué hace/no hace** |
| Privacidad/desconfianza | Consentimiento granular, cifrado, panel de privacidad (descarga/borrado) |
| Comercios sin QR estándar | Plantillas flexibles, **correo** y **carga manual** como fallback |
| Abuso de puntos | Antifraude: deduplicación, hash de archivo, límites por comercio/tiempo |
| Fatiga por notificaciones | Horario silencioso, **digest** semanal, IA ajusta frecuencia |

---

## 🔌 Client–Server Model (cómo se comunica)

**Flujo e-factura (QR / correo / carga):**
1. App envía payload/archivo al **API**.  
2. Servicio de **parseo/OCR** normaliza y valida.  
3. Se guarda en **DB** y se encola para **clasificación ML** y **puntos**.  
4. App actualiza **dashboard** y **plantita** (progreso y puntos).  
5. **OPECITO** genera insights (“vas 12% sobre presupuesto en Alimentación”).  
6. **Recordatorios** se programan según reglas del usuario.

**Endpoints (ejemplo):**
- `POST /auth/otp` · `POST /auth/callback`  
- `POST /ingest/qr` · `POST /ingest/upload` · `POST /ingest/email-webhook`  
- `GET /invoices?filters` · `GET /analytics/summary` · `GET /analytics/forecast`  
- `POST /classify/feedback`  
- `POST /reminders` · `GET /reminders`  
- `GET /rewards/balance` · `POST /rewards/redeem`  
- `POST /ai/opecito/query`

---

## 🌱 Reglas de puntos (propuesta inicial)

- Puntos calculados por **monto** (no número de facturas).  
- Fórmula sugerida: `puntos = k * ln(1 + monto_COP)` (crecimiento sub-lineal para evitar trampas).  
- **Solo e-facturas** suman puntos; **físicas** no (sirven para análisis).  
- Bonos por **racha** de e-facturas (semana/mes).  
- Antifraude: deduplicación (hash + metadatos), límites por comercio/tiempo.

---

## 🌍 Impacto ambiental (métricas)

- **Papel térmico evitado** (m/rollos) por usuario/mes.  
- **CO₂ estimado evitado** por no imprimir.  
- **% mix digital:** e-factura vs factura física (queremos tendencia al alza en digital).  

---

## 🗺️ Roadmap (8–10 semanas sugeridas)

- **S1–S2 (MVP):** Onboarding QR · Ingesta e-facturas · OCR básico · Clasificación + Dashboard · OPECITO v1 · Recordatorios · Puntos base  
- **S3–S4:** Mejoras OCR/ML · Exportación fiscal · Catálogo de canjes v1 · Impacto ambiental en dashboard  
- **S5–S6:** Conexiones de correo guiadas · Compartición con contador · Antifraude ampliado  
- **S7–S8:** Predicciones mejoradas · Recomendaciones personalizadas · Campañas con comercios

---

## 📎 Notas rápidas de implementación (Expo/React Native)

- **Módulos clave:** cámara/QR (expo-camera, expo-barcode-scanner), notificaciones (expo-notifications), archivos (expo-file-system), autenticación OTP, charts (recharts/victory).  
- **Estados sensibles:** colas locales para offline, sincronización al volver a conectar.  
- **Accesibilidad:** tamaños escalables, roles accesibles, foco correcto tras escanear.  

---


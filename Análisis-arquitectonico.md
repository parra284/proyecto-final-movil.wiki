# Koins — Especificación 

> **Objetivo:** Centralizar **todas** las facturas (electrónicas y físicas) en una sola app, reducir el uso de facturas físicas mediante incentivos de facturación electrónica, ayudar a organizar **finanzas personales**, y ofrecer **predicciones**, **recordatorios** y **recompensas**.  
> **IA:** `PESITO` analiza tus facturas y da tips de ahorro.

Figma: https://www.figma.com/make/tQGUC20DmAsd0Wcd2sJA6u/Koins-Mobile-Finance-App?node-id=0-1&t=3QTqr5oLhLdPVYaK-1

---

## Success Criteria 

### Autenticación
**Objetivo**: Permitir a los usuarios registrarse e ingresar de forma segura, rápida y confiable.

- El usuario puede registrarse con correo y contraseña válidos.
- El usuario puede iniciar sesión con sus credenciales o con Google.
- El sistema valida contraseñas incorrectas y muestra mensajes de error claros.
- Se almacena de forma segura la sesión (Supabase Auth).
- Tiempo promedio de registro inferior a 1 minuto.

### Dashboard
**Objetivo**: Mostrar una visión clara y actualizada de las finanzas del día.

- Muestra los gastos, ingresos y puntos del día actual.
- Se actualiza automáticamente al registrar una nueva factura o gasto.
- Permite agregar manualmente gastos o ingresos.
- Indica correctamente si una factura es electrónica o manual en mínimo el 70% de los casos.
- El botón de agregar funciona y abre el formulario de agregar correspondiente.
- La interfaz presenta la información esencial de forma clara (máximo 5 elementos principales visibles).

### Historial
**Objetivo**: Permitir consultar facturas y transacciones anteriores de forma simple y ordenada.

- Permite filtrar por tipo, categoría o fecha.
- Las facturas electrónicas están claramente identificadas.
- Los datos coinciden con el registro guardado en la base de datos.
- Se puede visualizar, editar cada movimiento, o eliminarlo si es manual.
- El desplazamiento funciona sin bloqueos.

### Estadísticas
**Objetivo**: Brindar análisis visual y predicciones útiles de los hábitos financieros del usuario.

- Muestra correctamente los totales de ingresos, gastos y balance mensual.
- Los gráficos reflejan datos reales de la base de datos.
- Se actualizan automáticamente tras cada nuevo registro.
- El impacto ecológico se calcula correctamente.

### Predicciones y recordatorios
**Objetivo**: Ofrecer predicciones y recordatorios con base en los datos del usuario, tanto manuales como automaticos.

- Los recordatorios y predicciones se generan y muestran en tiempo real.
- Usa los datos de las estadísticas para generar predicciones utiles.
- Genera recordatorios automaticos con pagos repetitivos.
- Permite la creación de recordatorios de manera manual.

### Puntos

**Objetivo**: Fomentar el uso de facturas electrónicas mediante recompensas.

- Los puntos se otorgan solo al registrar facturas electrónicas válidas.
- El puntaje se actualiza automáticamente con cada nueva factura.
- Los niveles del usuario cambian correctamente según los umbrales definidos.
- El historial de puntos ganados y canjeados es consultable.
- El canje de recompensas descuenta puntos y registra la transacción.

### Chatbot

**Objetivo**: Ofrecer soporte financiero mediante conversación natural.

- Responde correctamente preguntas básicas de finanzas personales.
- Permite consultar el estado del usuario (gastos, puntos, metas).
- Ofrece consejos financieros relevantes en mínimo el 60% de los casos.
- La interfaz de chat es fluida y permite enviar y recibir mensajes sin errores.
- Tiempo de respuesta promedio menor a 10 segundos en > 70% de los casos.

### Conexión con facturas

**Objetivo**: Detectar automáticamente facturas electrónicas y diferenciarlas de facturas manuales.

- Puede leer archivos PDF o XML subidos manualmente.
- Identifica correctamente facturas electrónicas mediante detección de CUFE, NIT o formato DIAN.
- Extrae monto, fecha y comercio con precisión superior al 80%.
- Detecta automáticamente nuevas facturas al conectar el correo.
- Registra las facturas sin duplicados.
- Procesamiento promedio por factura inferior a 30 segundos en el 80% de los casos.

### Configuración

**Objetivo**: Permitir la personalización y el control metas del usuario.

- El usuario puede editar su nombre, foto y metas financieras.
- Permite activar o desactivar recordatorios y conexión con correo.
- Las preferencias se guardan y mantienen después de cerrar la app.
- Los cambios de moneda o país afectan todos los cálculos.
- Cumple con las buenas prácticas de privacidad y protección de datos.
- Permite modo claro y oscuro.

### Rendimiento y experiencia de usuario

**Objetivo**: Garantizar una experiencia fluida, rápida y confiable.

- Tiempo de carga inicial menor a 10 segundos.
- Navegación entre pestañas menor a 1 segundo.
- No más de un error crítico por cada 100 sesiones.
- Interfaz accesible, con texto legible y soporte para modo oscuro.
- Funcionalidad offline básica disponible para historial y puntos.

---

## 👤 User Stories 

### MVP (prioridad)
1. **Onboarding por QR:** escanear un QR para registrarme sin formularios largos.  
2. **Auto-centralización:** que mis **e-facturas** se guarden solas y por **categoría/período**.  
3. **Escaneo de físicas:** fotografiar factura física para digitalizar (no da puntos; solo análisis).  
4. **Tablero financiero:** ver **gasto por categoría/comercio**, tendencias y comparativos.  
5. **Predicción de gastos:** ver una **proyección** de gasto por categoría para el próximo mes.  
6. **Recordatorios:** configurar **avisos de pagos** (luz, arriendo, tarjeta).  
7. **Puntos verdes proporcionales:** ganar **puntos según el monto** de e-facturas.  
8. **PESITO (IA):** recibir **tips de ahorro** y **alertas** de gastos inusuales.  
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

## 📋 Requirements 
### Funcionales
- **Autenticación:** email + OTP; social opcional.  
- **Lector QR:** para onboarding y para agregar facturas.  
- **Ingesta multipropósito:**  
  - Reenvío por **correo** (alias `@inbio.app`).  
  - Carga manual **PDF/imagen/XML**.  
  - **QR** del comercio.  
- **OCR/Parsing:** extraer fecha, emisor/NIT, subtotal, IVA, total, método de pago, categoría sugerida.  
- **Clasificación automática:** etiqueta primaria/ secundaria; corrección manual que entrena el modelo.  
- **PESITO (IA):** chat contextual (gasto, objetivos, anomalías) en lenguaje simple.  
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
| Expectativas altas de IA | “Scope guardrails” en PESITO, mensajes claros de **qué hace/no hace** |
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
5. **PESITO** genera insights (“vas 12% sobre presupuesto en Alimentación”).  
6. **Recordatorios** se programan según reglas del usuario.

**Endpoints (ejemplo):**
- `POST /auth/otp` · `POST /auth/callback`  
- `POST /ingest/qr` · `POST /ingest/upload` · `POST /ingest/email-webhook`  
- `GET /invoices?filters` · `GET /analytics/summary` · `GET /analytics/forecast`  
- `POST /classify/feedback`  
- `POST /reminders` · `GET /reminders`  
- `GET /rewards/balance` · `POST /rewards/redeem`  
- `POST /ai/pesito/query`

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

- **S1–S2 (MVP):** Onboarding QR · Ingesta e-facturas · OCR básico · Clasificación + Dashboard · PESITO v1 · Recordatorios · Puntos base  
- **S3–S4:** Mejoras OCR/ML · Exportación fiscal · Catálogo de canjes v1 · Impacto ambiental en dashboard  
- **S5–S6:** Conexiones de correo guiadas · Compartición con contador · Antifraude ampliado  
- **S7–S8:** Predicciones mejoradas · Recomendaciones personalizadas · Campañas con comercios

---

## 📎 Notas rápidas de implementación (Expo/React Native)

- **Módulos clave:** cámara/QR (expo-camera, expo-barcode-scanner), notificaciones (expo-notifications), archivos (expo-file-system), autenticación OTP, charts (recharts/victory).  
- **Estados sensibles:** colas locales para offline, sincronización al volver a conectar.  
- **Accesibilidad:** tamaños escalables, roles accesibles, foco correcto tras escanear.  

---


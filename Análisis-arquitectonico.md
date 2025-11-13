# Koins — Especificación 

> **Objetivo:** Centralizar **todas** las facturas (electrónicas y físicas) en una sola app, reducir el uso de facturas físicas mediante incentivos de facturación electrónica, ayudar a organizar **finanzas personales**, y ofrecer **predicciones**, **recordatorios** y **recompensas**.  
> **IA:** `PESITO` analiza tus facturas y da tips de ahorro.

Figma: https://www.figma.com/make/tQGUC20DmAsd0Wcd2sJA6u/Koins-Mobile-Finance-App?t=Sor72EpkGLG35oMX&fullscreen=1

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

## Historias de Usuario

### Autenticación
- Como usuario, quiero registrarme con mi correo y contraseña para acceder a mi cuenta de manera segura.
- Como usuario, quiero iniciar sesión con Google para no tener que recordar una contraseña adicional.
- Como usuario, quiero recibir mensajes claros si ingreso credenciales incorrectas.
- Como usuario, quiero mantener mi sesión activa sin tener que iniciar sesión constantemente.

### Dashboard
- Como usuario, quiero ver mis gastos, ingresos y puntos del día actual.
- Como usuario, quiero que los datos se actualicen automáticamente al registrar nuevas facturas.
- Como usuario, quiero agregar manualmente gastos o ingresos desde el panel principal.
- Como usuario, quiero identificar fácilmente si una factura es electrónica o manual.
- Como usuario, quiero que la información esencial esté visible y sea fácil de entender.

### Historial
- Como usuario, quiero consultar mis facturas y transacciones anteriores.
- Como usuario, quiero filtrar los registros por tipo, categoría o fecha.
- Como usuario, quiero visualizar, editar o eliminar mis registros manuales.
- Como usuario, quiero que el desplazamiento sea fluido y sin bloqueos.

### Estadísticas
- Como usuario, quiero ver totales de ingresos, gastos y balance mensual.
- Como usuario, quiero visualizar gráficos claros basados en mis datos reales.
- Como usuario, quiero que las estadísticas se actualicen automáticamente con cada nuevo registro.
- Como usuario, quiero conocer mi impacto ecológico.

### Predicciones y Recordatorios
- Como usuario, quiero recibir recordatorios automáticos de pagos recurrentes.
- Como usuario, quiero crear mis propios recordatorios manuales.
- Como usuario, quiero ver predicciones útiles basadas en mis hábitos financieros.

### Puntos
- Como usuario, quiero ganar puntos al registrar facturas electrónicas válidas.
- Como usuario, quiero ver mi puntaje y niveles actualizados automáticamente.
- Como usuario, quiero consultar mi historial de puntos ganados y canjeados.
- Como usuario, quiero canjear recompensas y ver el descuento aplicado en mis puntos.

### Chatbot
- Como usuario, quiero hacer preguntas sobre mis finanzas y recibir respuestas claras.
- Como usuario, quiero consultar mi estado financiero a través del chat.
- Como usuario, quiero recibir consejos financieros relevantes.
- Como usuario, quiero que el chat funcione de forma fluida y rápida.

### Conexión con Facturas
- Como usuario, quiero subir archivos PDF o XML para detectar facturas electrónicas.
- Como usuario, quiero que el sistema identifique automáticamente los datos clave de mis facturas.
- Como usuario, quiero que las facturas se registren sin duplicados.
- Como usuario, quiero conectar mi correo para que se detecten nuevas facturas automáticamente.

### Configuración
- Como usuario, quiero editar mi nombre, foto y metas financieras.
- Como usuario, quiero configurar recordatorios y conexión con correo.
- Como usuario, quiero cambiar moneda o país y ver los cálculos actualizados.
- Como usuario, quiero usar modo claro u oscuro.
- Como usuario, quiero mantener mis preferencias guardadas tras cerrar sesión.

### Rendimiento y Experiencia de Usuario
- Como usuario, quiero que la app cargue rápido y funcione sin errores.
- Como usuario, quiero navegar entre secciones sin demoras.
- Como usuario, quiero una interfaz accesible y con texto legible.
- Como usuario, quiero poder usar ciertas funciones básicas incluso sin conexión.

---

## Requerimientos

### Funcionales
1. Sistema de autenticación con correo, contraseña y Google.
2. Dashboard con actualización automática y botón de agregar registros.
3. Historial filtrable y editable.
4. Estadísticas con gráficos y cálculo ecológico.
5. Sistema de recordatorios y predicciones.
6. Módulo de puntos con niveles y canje de recompensas.
7. Chatbot con consultas financieras y estado del usuario.
8. Conexión con correo y lectura de facturas electrónicas (PDF/XML).
9. Configuración de usuario con personalización y modo oscuro.
10. Funcionalidad offline para historial y puntos.

### No Funcionales
1. Tiempo de carga inicial menor a 10 segundos.
2. Navegación entre pestañas menor a 1 segundo.
3. Seguridad de sesiones mediante Supabase Auth.
4. Procesamiento de facturas en menos de 30 segundos.
5. Tasa de error crítico menor a 1 por cada 100 sesiones.
6. Almacenamiento seguro y cumplimiento de privacidad de datos.

---

## Riesgos

1. **Fallas en detección de facturas electrónicas**: errores al leer o clasificar facturas pueden afectar el sistema de puntos.
2. **Problemas de integración con correo electrónico**: podría impedir la detección automática de nuevas facturas.
3. **Latencia del servidor o base de datos**: puede afectar la actualización en tiempo real del dashboard y las estadísticas.
4. **Errores de autenticación**: fallas en Supabase Auth o en OAuth de Google podrían bloquear el acceso de usuarios.
5. **Inexactitud en las predicciones financieras**: podría reducir la confianza del usuario.
6. **Problemas de compatibilidad en dispositivos móviles antiguos**: degradación del rendimiento.
7. **Pérdida de datos locales en modo offline**: riesgo si no se implementa una correcta sincronización.

---

## Limitaciones

1. La precisión en la detección de facturas depende del formato del documento y la calidad del archivo.
2. Las predicciones financieras se basan únicamente en los datos disponibles del usuario.
3. La conexión con correo solo es posible en servicios compatibles.
4. La funcionalidad offline será parcial (historial y puntos).
5. El sistema no garantiza soporte instantáneo en el chatbot, solo respuestas automatizadas.
6. Las recompensas del sistema de puntos dependen del catálogo configurado.
7. Los cálculos ecológicos son estimaciones, no mediciones exactas.
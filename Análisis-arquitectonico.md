# SUCCESS CRITERIA
Definición: Condiciones medibles que indican que el proyecto cumple sus objetivos.

Comportamiento esperado y criterios:
- Activación rápida: 85% de nuevos usuarios completa el onboarding en menos de 3 minutos y añade al menos 1 widget.
- Interacciones diarias: Mediana de 3 acciones registradas por día (agua, respiración, sueño, journal).
- Meditaciones fluidas: 95% de las sesiones se inician en menos de 2 segundos desde el tap.
- Fiabilidad: Disponibilidad mensual del servicio ≥ 99.5% y tasa de error de las operaciones < 1%.
- Latencia percibida: Respuestas habituales visibles para el usuario en menos de 300 ms en el 95 percentil.
- Marketplace efectivo: Al menos 5% de conversión a reserva entre quienes visitan 3 o más perfiles de profesionales.
- North Star Metric: Rutinas completadas por usuario por semana (objetivo de crecimiento sostenido semana a semana).

# USER STORIES
Propósito: Capturar necesidades desde la perspectiva del usuario final.

Historias prioritarias (MVP):
1.	Como usuario, quiero responder una encuesta breve para recibir un plan de 7 días con widgets iniciales.
2.	Como usuario, quiero añadir, quitar y reordenar widgets en mi tablero para enfocarme en mis metas.
3.	Como usuario, quiero registrar agua en un solo toque y ver mi progreso diario y mi racha.
4.	Como usuario, quiero definir mi hora de dormir y marcar cuando me acuesto y me levanto.
5.	Como usuario, quiero iniciar una respiración/meditación de 2–5 min guiada con animación y sonido.
6.	Como usuario, quiero pedirle al asistente de IA que adapte mi plan cuando falto dos días seguidos.
7.	Como usuario, quiero buscar y reservar una consulta breve con un profesional verificado.

Historias “should”:
- Ver un resumen semanal con rachas, logros y recomendaciones.
- Recibir recordatorios inteligentes no intrusivos.
- Escribir un journal con prompts diarios y, si deseo, compartirlo en un espacio seguro.

# REQUIREMENTS
Definición: Especificaciones que el sistema debe cumplir.

Funcionales:
- Autenticación simple (correo y opción de acceso con cuentas populares).
- Gestión de widgets personales (agua, sueño, meditación, journal, enfoque).
- Registro de acciones y progreso diario por widget.
- Asistente de IA con sugerencias y capacidad de proponer ajustes al plan semanal.
- Directorio de profesionales con perfiles, disponibilidad y reserva de citas.
- Notificaciones para hábitos y recordatorios de citas.
- Panel de progreso con rachas y resumen semanal.

No funcionales:
- Rendimiento perceptible ágil (tiempos de respuesta cortos y consistentes).
- Seguridad de cuentas y datos personales con buenas prácticas de protección.
- Disponibilidad alta y copias de seguridad periódicas.
- Cumplimiento básico de privacidad (consentimiento, exportación y borrado de datos).
- Accesibilidad: contraste, tamaños de fuente ajustables y navegación compatible con lectores de pantalla.
- Experiencia sin conexión limitada: visualización del tablero reciente y registro de acciones para sincronizar luego.

# CONSTRAINTS
Definición: Condiciones o límites que afectan el desarrollo y diseño.
- Tiempo: entrega de MVP en dos sprints (14 días).
- Tecnología: aplicación móvil híbrida con un backend administrado (BaaS).
- Presupuesto: uso de servicios escalables de bajo costo; pagos a través de un proveedor existente.
- Alcance de lanzamiento: primero hábitos base (agua, sueño, meditación) y asistente; comunidad avanzada y sincronizaciones se postergan.
- Privacidad: datos de bienestar tratados con consentimiento explícito y controles claros en la aplicación.

# RISKS
Definición: Eventos o condiciones que podrían afectar negativamente el éxito del proyecto.
- Abandono por fricción inicial.
Mitigación: onboarding ≤ 3 minutos, widgets precargados y tablero listo al terminar.
- Expectativas altas con el asistente de IA.
Mitigación: mensajes claros de alcance, respuestas seguras y recomendaciones basadas en reglas cuando sea necesario.
- Preocupaciones de privacidad.
Mitigación: consentimiento granular, controles para borrar/descargar datos y comunicación transparente.
- Baja oferta o no-show de profesionales.
Mitigación: verificación, calificaciones públicas y política de penalización/reembolso.
- Fatiga por notificaciones.
Mitigación: horario silencioso, frecuencia configurable y recordatorios inteligentes.

# CLIENT–SERVER MODEL
Descripción: La app móvil funciona como cliente ligero y se comunica con un servicio en la nube para autenticación, almacenamiento de progreso, recomendaciones del asistente y gestión de reservas con profesionales.

Flujo típico:
1.	El usuario abre la app y ve su tablero de widgets con datos recientes cargados desde la nube y desde cache local.
2.	Al realizar una acción (por ejemplo, añadir agua), la app registra el evento localmente y lo sincroniza con el servidor.
3.	Para meditar o respirar, la app inicia la sesión y al finalizar envía el resultado para actualizar rachas y el resumen semanal.
4.	El asistente recibe una consulta del usuario, genera una respuesta y puede sugerir ajustes al plan que la app aplica tras confirmación.
5.	En la sección de profesionales, la app obtiene perfiles, disponibilidad y permite reservar una cita; el proveedor de pagos confirma y notifica el resultado.
6.	El servidor envía notificaciones (hábitos y recordatorios de citas) respetando la configuración del usuario.


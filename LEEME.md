# Piloto navegable · Extensión virtual para ganaderos 2027

Base visual: mockups estáticos v0.2 autorizados por el equipo. Implementación local del 1 de diciembre de 2026, con datos ficticios. No es un producto aprobado por la federación ganadera.

## Abrir

Abra `index.html` con doble clic en un navegador que permita JavaScript. Mantenga `index.html`, `app.css` y `app.js` en la misma carpeta. No necesita servidor, instalación, internet, dependencias ni CDN. El selector inicial permite entrar a los cuatro roles; «Cambiar de rol» conserva la práctica.

La vista del productor ocupa como máximo 430 px y se adapta a pantallas menores, con desplazamiento vertical y texto base de 16 px. Use Tab y Enter para recorrer los controles; el foco es visible.

## Recorrido sugerido con productores (10–15 minutos)

1. Entre a **Productor (celular)**. Compruebe que reconoce la finca ficticia La Esperanza y encuentra «Mi autodiagnóstico».
2. Active **Modo sin señal (simulado)**. Responda las seis preguntas, una por pantalla; vuelva con «Atrás» y cambie una respuesta. Pruebe «No sé» y «Prefiero no responder», que se guardan como respuestas diferentes.
3. Use «Guardar y salir», vuelva al cuestionario y recargue el navegador. El avance debe conservarse cuando el navegador permite almacenamiento local. Observe «Guardado en el celular» y «Pendiente de envío»; quite el modo sin señal y pulse «Simular envío» para ver «Enviado · simulación local».
4. Abra **Su informe**. Pruebe opciones variadas: las primeras tres opciones equivalen a Bien, Mejorar y Atender. Agua y bienestar usa la mayor necesidad de sus dos preguntas. Si alguna respuesta del área es desconocida o reservada, muestra «Sin información»; no la califica como mala. Se presentan tres recomendaciones, priorizando información pendiente y necesidades mayores.
5. Elija **Hablar con mi secretario técnico**. Seleccione fecha completa, hora de Colombia y modalidad; revise el resumen antes de confirmar. Sin señal queda pendiente; al simular envío pasa a «Solicitud enviada». «Simular confirmación del técnico» produce «Cita confirmada». Pruebe también corregir, reprogramar y cancelar.
6. Entre al **Asistente**. Escriba «¿Qué hago en verano?» o «¿Cómo reviso el agua?». Una pregunta sin palabras reconocidas ofrece atención humana. Toque el micrófono: Grabando → Detener grabación → Transcrito, «¿Es correcto?» → corregir texto o confirmar. No se activa el micrófono real. El modo sin señal impide enviar consultas.
7. Cambie a **WhatsApp (simulado)**. Inicie el diagnóstico, responda tres preguntas mediante botones, simule la nota de voz y confirme «tengo cuatro potreros». «Corregir» vuelve a las opciones de potreros. Continúe en Productor para completar las preguntas restantes: ambos canales comparten las respuestas locales.
8. Cambie a **Secretario técnico**. Filtre la bandeja por prioridad o estado, seleccione un caso, revise su expediente, edite la recomendación y pulse **Enviar plan**. El estado cambia, pero no se presume aceptación del productor. Para La Esperanza, cambie a Productor → Mi finca y acepte el plan de ejemplo.
9. Abra **Dirección técnica (tablero)**: cuatro KPI, barras con cantidades accesibles y tabla de gestión. Los planes enviados en esta práctica se actualizan; los cursos e impresiones también cambian; los demás indicadores representan un corte histórico ficticio.

Durante la prueba, observe si la persona distingue guardar de enviar, puede regresar y corregir, interpreta el semáforo sin depender del color y reconoce la fecha y modalidad de la cita. Valide en teléfonos de 360–430 px, a 320 px y con ampliación del texto al 200 %. No registre datos personales reales en este prototipo.

## Recorrido de la escuela de cursos (5–8 minutos)

1. **Productor → Cursos**: vea los cuatro cursos, la ruta, el progreso y el banner «Jornada de vacunación» con etiqueta GREMIO. La práctica contiene una lección por curso; no reproduce la cantidad completa de lecciones del mockup.
2. Abra **Agua limpia para su ganado**. Pulse Play cuatro veces: cada pulsación avanza 25 % de la barra del video simulado. Revise sello Extensión ganadera y subtítulos; active **Calidad baja** y **Descargar para ver sin señal**. Puede repetir el video.
3. Lea **Lo más importante**. Simule descargar PDF y audio. El PDF muestra un logo tipográfico de muestra, no el arte oficial; no se crean archivos ni se reproduce multimedia real.
4. Abra el **quiz**. Conteste tres preguntas: cada respuesta muestra retroalimentación inmediata. Aprueba con al menos 2 de 3; las respuestas correctas son primera, segunda y tercera opción, respectivamente. Al aprobar aparece **Constancia lista**, la lección se marca y el catálogo llega a 100 %. Pruebe errores y **Reintentar quiz**. Una aprobación previa se conserva al repasar; no se emite una constancia real.
5. Vuelva a la lección y pulse **Simular subir foto** en el reto del bebedero. Aparece «Reto cumplido · verificado por IA, sujeto a revisión del secretario». La imagen es ilustrativa: no hay cámara ni carga de archivos.
6. **WhatsApp (simulado)**: al final están la lección del día, el mismo video y reto, el acceso al curso/quiz y **Su gremio informa**. Ambos canales comparten progreso y evidencia.
7. **Secretario → La Esperanza**: revise «Cursos: X de Y · retos verificados: N». En evidencias pendientes pulse **Pedir nueva foto**; vuelva a Productor o WhatsApp y simule reenviarla. Regrese al secretario y pulse **Aprobar**: retos verificados pasa a 1. Los demás predios tienen sus contadores en cero y no muestran esta evidencia.
8. **Tablero**: compruebe las filas **Cursos completados** e **Impresiones de publicidad institucional**. Una impresión corresponde a una entrada al catálogo o WhatsApp; interactuar dentro de esa vista no suma impresiones. Son contadores locales, no métricas reales de audiencia.
9. Recargue: el progreso del video, respuestas, aprobaciones, descargas simuladas, calidad, evidencia e impresiones se conservan con la misma clave local. Pruebe también el modo sin señal. Si el almacenamiento está bloqueado, el recorrido funciona durante la sesión y avisa que no se pudo guardar.

## Qué es simulado y qué se conserva

- Todos los productores, predios, cursos, casos, estadísticas y franjas de agenda son ficticios y se definen en `app.js`.
- IA, guías equipo técnico, transcripción, WhatsApp, envío, confirmación de citas e integración Campus son simulados. Las etiquetas de fuente identifican referencias ilustrativas, no documentos consultados ni citas verificadas. No hay prescripción veterinaria ni puntuación validada por equipo técnico.
- `localStorage` conserva respuestas, paso, modo sin señal, estados de envío, cita, planes y escuela de cursos usando la clave `extension-virtual-piloto-v1`. Las lecturas y escrituras tienen `try/catch`. Si falla, se avisa que el avance vive solo en la sesión; no se promete recuperación al cerrar.
- El almacenamiento bajo `file://` depende del navegador y de la ubicación del archivo. No se sincroniza entre dispositivos. Los chats, la conversación WhatsApp y el borrador de cita previo a confirmar son temporales. Para reiniciar desde cero, elimine esa clave en el almacenamiento del navegador.
- «Enviado» solo cambia un estado local. No hay servidor ni solicitudes de red; la política de contenido bloquea conexiones y medios. No hay autenticación, consentimiento real, roles protegidos, reservas concurrentes, notificaciones, tratamiento de audios, PWA instalable ni integración externa.
- Reprogramar elimina la solicitud previa de demostración y abre una nueva selección. No existe reserva real ni disponibilidad en tiempo real.
- HU-01 a HU-06 están representadas parcialmente por los recorridos solicitados; HU-07 incluye ahora catálogo, lección, quiz y reto simulados; HU-08 se apoya en este recorrido de práctica. Este prototipo no implica aceptación de las HU ni cumplimiento de sus criterios de producción.

## Comprobación realizada

- `node --check 05-piloto/app.js`: correcto.
- Ejecución local en Node/VM con DOM simulado: selector de roles, seis respuestas y cálculo del semáforo, solicitud sin señal, envío y confirmación, micrófono/transcripción, tres preguntas WhatsApp, envío y aceptación de plan, tablero, recuperación desde almacenamiento y almacenamiento bloqueado: correctos.
- Escuela: comprobación Node/VM con DOM simulado aprobada para catálogo, avance del video, calidad, descargas, quiz fallido y aprobado, solicitud de nueva foto y aprobación, aislamiento entre predios, WhatsApp, contadores, recarga, migración del estado anterior y almacenamiento bloqueado. Regresión del diagnóstico aprobada.
- Recorrido revisado mentalmente: inicio → diagnóstico → informe → cita → asistente; WhatsApp → Productor; secretario → plan → Mi finca → tablero.
- No se ejecutó un navegador gráfico ni pruebas con productores: quedan pendientes la verificación visual en celulares, lector de pantalla y ampliación de texto. No se instalaron herramientas para la comprobación.

Solo se crearon los cuatro archivos de `05-piloto/`; no se modificaron mockups, propuesta, backlog ni estado compartido del equipo, conforme al límite de este encargo.

Actualización GPT · 1-dic-2026: escuela integrada en los cuatro recorridos; cambios limitados a `05-piloto/`. No se actualizó el estado compartido fuera de esa carpeta por el límite expreso del encargo.

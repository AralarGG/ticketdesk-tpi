# TicketDesk: Plan de Evolución

## Documento base: Trabajo Final Integrador UTN TUPaD

Este documento reúne lo que la primera versión de TicketDesk no incluye y propone cómo incorporarlo. Para cada ampliación indica qué es, por qué conviene, qué falta implementar y qué se necesita para hacerlo. Las ampliaciones se ordenan en tres fases, según su urgencia y su esfuerzo.

Las funcionalidades que se dejaron fuera del alcance desde el inicio (notificaciones, chat en tiempo real, métricas e integraciones) figuran también en el `README.md`. Las limitaciones concretas de la implementación actual están descritas en `reglas-negocio-ticketdesk.md` y en `criterios-aceptacion-ticketdesk.md`.

---

## 1. Criterios de priorización

| Criterio | Qué significa |
|---|---|
| Impacto en el uso | Cuánto mejora la tarea diaria del cliente o del personal de soporte |
| Seguridad y calidad | Si reduce un riesgo o evita que un cambio rompa una regla |
| Esfuerzo | Cuánto cambio exige en la base de datos, la API y las pantallas |
| Dependencias | Si otra ampliación necesita de esta para poder hacerse |

## 2. Qué ya está preparado

La primera versión se diseñó pensando en que crezca. Estas decisiones facilitan las ampliaciones:

| Decisión de diseño | Qué facilita |
|---|---|
| Historial genérico de cambios, para cualquier entidad | Auditar las acciones nuevas sin crear tablas de historial |
| Módulos habilitables por empresa, guardados como JSONB | Sumar funciones nuevas que cada empresa active o no, sin migrar el esquema |
| Respuestas de la API con objetos de transferencia | Agregar campos nuevos sin exponer datos internos |
| Audio original y transcripción guardados en cada ticket por voz | Evaluar mejoras de la categorización con datos reales |
| Tareas programadas y reglas centralizadas en los servicios | Cambiar plazos y reglas en un solo lugar |

## 3. Resumen del plan

| Fase | Objetivo | Ampliaciones |
|---|---|---|
| Fase 1, corto plazo | Completar lo que quedó a medias y fortalecer la base | 1. Pruebas automatizadas, 2. Reclamo formal y responsable externo, 3. Registro y contraseñas más seguros, 4. Notificaciones y restablecer contraseña, 5. Restringir el nivel Crítico |
| Fase 2, mediano plazo | Mejorar la operación diaria del equipo de soporte | 6. Notas internas, 7. Tickets relacionados e incidentes masivos, 8. Tiempo objetivo más preciso, 9. Control de concurrencia, 10. Sesiones más seguras, 11. Reparto del trabajo |
| Fase 3, largo plazo | Evolucionar el producto | 12. Tableros por rol y métricas, 13. Uso en el celular y chat, 14. Voz con un modelo de lenguaje e integraciones |

---

## 4. Fase 1: completar y fortalecer

### 1. Pruebas automatizadas del código

- **Qué es.** Pruebas que se ejecutan solas y comprueban las reglas del sistema cada vez que se cambia el código.
- **Por qué.** Hoy el sistema se verifica con scripts sobre la aplicación en línea y con recorridos manuales. No hay pruebas unitarias, así que un cambio puede romper una regla sin que se note hasta ejecutar esos scripts.
- **Qué falta implementar.** Pruebas unitarias de los servicios (por ejemplo, las transiciones de estado y las tareas automáticas), pruebas de integración de los controladores, pruebas de los componentes del frontend y su ejecución automática en cada commit.
- **Qué se necesita.** Las herramientas de prueba de cada tecnología, una base de datos de prueba y un flujo automático en GitHub.

### 2. Reclamo formal y responsable externo

- **Qué es.** Marcar un ticket como reclamo formal y registrar al responsable externo que interviene cuando el caso excede al software (requerimientos RF7 y regla RN18).
- **Por qué.** Los dos campos ya existen en el modelo de datos y en la respuesta de la API, pero no hay forma de completarlos. Es una funcionalidad a medias.
- **Qué falta implementar.** Una operación en la API que los modifique, solo para el personal, con registro en el historial, y una sección en el detalle del ticket para cargarlos.
- **Qué se necesita.** Un endpoint y su validación, una pantalla y los casos de prueba de los criterios CA-RF7.

### 3. Registro y contraseñas más seguros

- **Qué es.** Controles adicionales al crear cuentas y tickets.
- **Por qué.** La pantalla de registro exige 8 caracteres, pero la API no lo vuelve a comprobar. Además, cualquier persona puede registrarse como cliente de una empresa y no hay límite de tickets por cliente.
- **Qué falta implementar.** Validar la contraseña en la API, permitir el registro solo por invitación, aprobación o dominio de email, y limitar la cantidad de tickets que un cliente puede crear en un período.
- **Qué se necesita.** Un estado de cuenta pendiente de aprobación o una tabla de invitaciones, y un contador de tickets por cliente y período.

### 4. Notificaciones por email y restablecer la contraseña

- **Qué es.** Avisos al cliente cuando su ticket cambia, y un flujo de "olvidé mi contraseña".
- **Por qué.** Hoy el cliente tiene que entrar al sistema para enterarse de los cambios. Un ticket resuelto se cierra solo a las 72 horas, y si el cliente no lo vio, pierde la oportunidad de reabrirlo. Como la contraseña no se puede recuperar, hoy tampoco existe la opción de restablecerla.
- **Qué falta implementar.** El envío de emails ante cada cambio de estado y ante una respuesta del agente, un aviso previo al cierre automático, y un enlace de restablecimiento con vencimiento.
- **Qué se necesita.** Un servicio de envío de correo, plantillas de mensajes, una tabla de tokens de restablecimiento y las pantallas "Olvidé mi contraseña" y "Nueva contraseña".

### 5. Restringir el nivel Crítico

- **Qué es.** Que solo los supervisores puedan asignar el nivel Crítico y que el motivo sea obligatorio.
- **Por qué.** Hoy lo puede asignar cualquier agente, con motivo opcional. Es una decisión de la primera versión para priorizar la agilidad ante una emergencia, pero concentra una decisión importante sin control.
- **Qué falta implementar.** La validación en el cambio de nivel, el ocultamiento de la opción para los agentes y la actualización de la regla RN8 y de los criterios.
- **Qué se necesita.** Un cambio acotado en el servicio de tickets y en la pantalla de detalle, con sus pruebas.

---

## 5. Fase 2: mejorar la operación

### 6. Notas internas

- **Qué es.** Comentarios que solo ve el personal de soporte.
- **Por qué.** La conversación de cada ticket es una sola y la ve también el cliente, por lo que el personal no puede dejarse indicaciones sin que el cliente las lea. Hoy el único canal interno es el motivo de cada acción.
- **Qué falta implementar.** Un campo que marque el comentario como interno, una regla para que el servidor no los devuelva cuando consulta un cliente, y una casilla en la pantalla para escribirlos.
- **Qué se necesita.** Una columna nueva en los comentarios, un ajuste en la consulta y en la creación de comentarios, y pruebas de que el cliente nunca los recibe.

### 7. Tickets relacionados e incidentes masivos

- **Qué es.** Vincular tickets repetidos entre sí y resolver en lote los que reportan una misma falla.
- **Por qué.** Cada ticket es independiente. Si un cliente repite su reclamo, o si una falla general genera muchos tickets iguales, cada uno se atiende por separado. Y tras el cierre, un cliente disconforme crea un ticket nuevo que no queda vinculado al anterior.
- **Qué falta implementar.** Marcar un ticket como duplicado de otro principal, avisar al crear un ticket si el cliente ya tiene uno abierto sobre lo mismo, búsqueda por texto y por fechas, selección múltiple, respuestas predefinidas y acciones en lote con un solo motivo.
- **Qué se necesita.** Una relación entre tickets o una entidad "incidente" que los agrupe, endpoints de búsqueda y de acción en lote, y pantallas de selección. Cada ticket conservaría su historial, y el cliente podría reabrir el suyo si su caso no era parte del incidente.

### 8. Tiempo objetivo más preciso

- **Qué es.** Contar el tiempo objetivo desde el cambio de nivel, y que los plazos del cierre y del rebote se configuren por empresa.
- **Por qué.** El vencimiento se calcula desde la creación del ticket, por lo que un ticket antiguo que pasa a Crítico figura vencido de inmediato. Además, los plazos de 72 horas y de 5 días son constantes del código.
- **Qué falta implementar.** Guardar la fecha del último cambio de nivel, calcular el vencimiento a partir de ella, y mover los plazos a la configuración de cada empresa, con su pantalla en Administración.
- **Qué se necesita.** Una columna nueva en los tickets, un ajuste en el cálculo del vencimiento y en las tareas automáticas, y campos nuevos en la configuración.

### 9. Control de concurrencia

- **Qué es.** Detectar cuando dos personas modifican el mismo ticket a la vez.
- **Por qué.** Hoy gana el último que guarda, y el primero no se entera de que su cambio se pisó.
- **Qué falta implementar.** Versionar el ticket, responder con un conflicto cuando la versión no coincide y avisar en la pantalla que el ticket cambió y hay que recargarlo.
- **Qué se necesita.** Un campo de versión en el ticket, el manejo del conflicto en el servicio y un mensaje en la interfaz.

### 10. Sesiones más seguras

- **Qué es.** Tokens de corta duración con renovación, posibilidad de revocarlos y almacenamiento más seguro.
- **Por qué.** El token dura 24 horas y no se puede renovar ni revocar. Además se guarda en el almacenamiento local del navegador, que es vulnerable a ataques de inyección de código.
- **Qué falta implementar.** Un token de acceso breve y otro de renovación, un mecanismo para invalidar tokens al cerrar sesión o cambiar la contraseña, y guardar el token en una cookie que el código de la página no pueda leer.
- **Qué se necesita.** Cambios en el inicio de sesión y en el filtro de seguridad, ajustes de CORS y del frontend, y pruebas de seguridad.

### 11. Reparto del trabajo

- **Qué es.** Reasignar en lote y asignar automáticamente.
- **Por qué.** Para desactivar a un agente hay que reasignar sus tickets abiertos de a uno, y la asignación depende siempre de una persona.
- **Qué falta implementar.** Una operación que reasigne todos los tickets de un agente, y una regla que asigne según la carga de cada persona o según la categoría.
- **Qué se necesita.** Un endpoint en lote, la regla de asignación y su configuración por empresa.

---

## 6. Fase 3: evolucionar el producto

### 12. Tableros por rol y métricas

- **Qué es.** Una pantalla de inicio propia para cada rol y reportes de desempeño.
- **Por qué.** Hoy todos los roles comparten la misma estructura de pantallas. Para evitar confusiones se agregó una identidad visual por rol, con su color, su icono y su banda. Falta que cada rol tenga además lo que necesita ver: el agente, sus tickets y vencimientos; el supervisor, la carga del equipo y los escalados; el administrador, el estado de su configuración. Tampoco hay reportes de tiempos de resolución ni de cumplimiento del tiempo objetivo.
- **Qué falta implementar.** Tableros por rol, indicadores (tiempo promedio de resolución, cumplimiento del tiempo objetivo, volumen por categoría) y comparativas entre empresas.
- **Qué se necesita.** Consultas agregadas en la base de datos, endpoints de reportes, gráficos en el frontend y la definición de los indicadores.

### 13. Uso en el celular y chat en tiempo real

- **Qué es.** Adaptar las pantallas a dispositivos móviles y sumar una conversación en vivo entre cliente y agente.
- **Por qué.** El sistema se diseñó y probó para el navegador de una computadora, y los comentarios se ven al recargar la pantalla.
- **Qué falta implementar.** Un diseño que se adapte al tamaño de pantalla y una conexión permanente entre el navegador y el servidor.
- **Qué se necesita.** Ajustes de estilo y pruebas en dispositivos reales, y una infraestructura que mantenga conexiones abiertas, algo que el plan gratuito actual del servidor, que se suspende por inactividad, no permite.

### 14. Voz con un modelo de lenguaje e integraciones

- **Qué es.** Que un modelo interprete lo que dice el cliente en lugar de contar palabras clave, y conectar el sistema con otras herramientas.
- **Por qué.** La sugerencia de categoría depende de una lista de palabras, y si ninguna coincide sugiere Consulta. Las integraciones evitarían tener que copiar información entre sistemas.
- **Qué falta implementar.** Reemplazar el conteo de palabras clave por un modelo que clasifique y resuma, manteniendo la confirmación del cliente, y conectar con herramientas de mensajería y de gestión de proyectos.
- **Qué se necesita.** Un servicio externo de inteligencia artificial, con su costo y las consideraciones de privacidad, y una evaluación de los aciertos usando los audios y las transcripciones que el sistema ya guarda. Para las integraciones, avisos hacia otros sistemas mediante webhooks.

---

## 7. Cómo se verificaría cada ampliación

Cada ampliación incorporaría sus criterios de aceptación en el formato de dado, cuando y entonces, y su caso de prueba en la verificación automática, igual que los requerimientos actuales. La matriz de trazabilidad se ampliaría con los requerimientos nuevos, sus casos de uso y los endpoints que se agreguen.

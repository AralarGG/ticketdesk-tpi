# TicketDesk: Uso de la Inteligencia Artificial

## Documento base: Trabajo Final Integrador UTN TUPaD

Este documento declara qué se hizo con inteligencia artificial en el desarrollo de TicketDesk e incluye un caso práctico real del proyecto.

## 1. Herramienta utilizada

Se utilizó **Claude**, un asistente de inteligencia artificial de Anthropic, mediante su aplicación de chat.

## 2. Qué se hizo con la inteligencia artificial

El proyecto es mío: elegí el tema, decidí que fuera genérico para varias empresas, definí el alcance y respondo por el resultado. La escritura del código del backend y del frontend la delegué en la herramienta por una cuestión de tiempos, indicándole los requisitos y las reglas que debía cumplir, y ejecutando y probando lo que producía. La tabla detalla, en cada área, qué aportó la herramienta y qué hice yo.

| Área | Qué aportó la herramienta | Qué hice yo |
|---|---|---|
| Análisis y diseño | Borradores del modelo de datos, las reglas de negocio, los flujos de usuario y los wireframes, y alternativas para cada decisión | Elegí entre las alternativas y definí el alcance |
| Backend | Soporte para el de diseño de la estructura del proyecto Spring Boot, entidades, servicios, repositorios y controladores | Escritura, prueba y reporte de errores |
| Seguridad | Explicación de JWT, BCrypt, Spring Security y CORS, y su implementación | Comprobé los permisos de cada rol con pruebas |
| Archivos en la nube | Explicación de Cloudinary y la integración para guardar fotos y audios | Creé la cuenta y configuré las credenciales como variables de entorno |
| Tickets por voz | Explicación de la Web Speech API y de la grabación de audio en el navegador, y su implementación junto con la sugerencia de categoría | Probé la grabación y la transcripción en el navegador, y verifiqué el audio y el texto guardados |
| Frontend | Aplicación React con TypeScript: pantallas, navegación por rol y consumo de la API | Indiqué qué debía mostrar cada pantalla, la probé con cada rol y reporté lo que había que ajustar |
| Despliegue | Guía paso a paso para Supabase, Render, Vercel y Docker | Creé y configuré los servicios, cargué las variables y verifiqué el sistema en línea |
| Pruebas | Scripts de PowerShell para la verificación automática | Los ejecuté sobre el sistema en línea y registré los resultados |
| Documentación | Matriz de trazabilidad, casos de uso, criterios de aceptación, diagramas, diccionario, estrategia de pruebas e informe | Los subí al repositorio |
| Identidad visual por rol | Implementación del color, el icono y la banda de cada rol | Definí qué cambiar para evitar la confusión entre roles y lo probé |

Varias tecnologías las conocí gracias a la herramienta, en particular Cloudinary, la Web Speech API y la grabación de audio del navegador, y el uso de JWT con Spring Security. En esos casos la herramienta me explicó qué eran y cómo se integraban, y yo comprobé que funcionaran en el sistema real.

## 3. Caso práctico: la categoría por defecto de la voz

**Contexto.** En la creación de tickets por voz, el sistema sugiere una categoría según las palabras clave del texto. Durante la redacción de los criterios de aceptación, el asistente afirmó que, si ninguna palabra clave coincidía, la categoría quedaba sin elegir y el cliente debía seleccionarla. Esa afirmación se incorporó a tres documentos: un caso de uso, un criterio de aceptación y la estrategia de pruebas. El criterio se marcó como verificado, apoyado en una prueba manual previa.

**El error.** La afirmación estaba expresada con seguridad, pero no estaba comprobada, y era incorrecta.

**Cómo se detectó.** Durante una revisión de toda la documentación se contrastaron las afirmaciones contra el código fuente. El servicio de voz define una categoría por defecto, Consulta, que se sugiere cuando ninguna palabra clave coincide. Además, la prueba manual anterior no permitía distinguir qué había ocurrido, porque la categoría la había elegido yo.

**Corrección.**

1. Se corrigieron los tres documentos.
2. El criterio de aceptación pasó de verificado a pendiente de prueba.
3. Se agregó un caso de prueba nuevo, que pide una sugerencia con un texto sin palabras clave.
4. Se ejecutó sobre el sistema en línea y confirmó que la categoría sugerida es Consulta.

**Qué dejó este caso.**

- Una respuesta de la herramienta es una hipótesis que hay que comprobar, por convincente que suene.
- La evidencia que vale es el código y la ejecución real, y no la descripción de lo que el código hace.
- Conviene que los documentos no den por verificado algo que no se probó.

## 4. Responsabilidad

Respondo por el resultado entregado. Las limitaciones conocidas del sistema están declaradas en `plan-futuro-ticketdesk.md`.

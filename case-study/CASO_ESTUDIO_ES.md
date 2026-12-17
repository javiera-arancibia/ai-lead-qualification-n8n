# Calificación de interesados con IA: de 2 min 22 s por caso a una respuesta en 13,5 segundos

**Javiera Arancibia** · Automatización y Operaciones con IA
**Herramientas:** n8n (en servidor propio, Docker) · API de Google Gemini · HubSpot CRM (API REST) · Gmail SMTP · Telegram · Webhooks · JSON
**Empresa:** Stockelo, un SaaS B2B que sincroniza stock y pedidos entre los canales de venta online de tiendas de Latinoamérica y EE.UU. Diseñé Stockelo como empresa demo para construir su operación comercial completa, de punta a punta, con herramientas reales, APIs reales y una medición del proceso manual antes de empezar.

▶️ **Mira la demo de 85 segundos:** https://youtu.be/TfwFwlz-QSA

![Dashboard de resultados](../images/dashboard_results.png)

## Resultados
Medidos con 40 interesados de prueba realistas, enviados de punta a punta por el sistema en funcionamiento y comparados con respuestas correctas escritas antes de construirlo.

| | A mano (cronometrado) | Con el sistema |
|---|---|---|
| Tiempo por interesado | 2 min 22 s | **13,5 s de mediana** hasta tener la respuesta en su correo (P95: 22 s) |
| Plan sugerido correcto | 1 de 5 | **33 de 34 (97 %)** |
| Cuenta grande bien clasificada | 2 de 5 | **34 de 34** (las 7 cuentas grandes detectadas, 0 falsas alarmas) |
| Respuesta en el idioma del cliente | 3 de 5 | **36 de 36** |
| Interesados perdidos · duplicados en el CRM | sin control | **0 · 0** |
| Spam bloqueado · intentos de manipulación resistidos | 0 de 1 resistido | **4 de 4 · 2 de 2** |

33 de los 40 casos se resolvieron sin intervención humana. Los otros 7 eran cuentas grandes que esperaron, a propósito, la aprobación rápida de una persona desde el correo.

**Impacto proyectado.** Interesados al mes × 82,5 % resueltos solos × 142 s ahorrados = **cerca de 9,8 horas al mes con 300 interesados y 16,3 horas con 500**, con herramientas que cuestan **USD 0 al mes**. Es una proyección conservadora: no suma el tiempo de escribir una respuesta completa ni el ahorro en cuentas grandes.

**Una semana funcionando solo (10–16 dic 2026).** El sistema corrió sin supervisión durante 7 días: **950 ejecuciones automáticas de flujos** (se pausan mientras el equipo duerme y se reanudan solas, incluso después de un reinicio), **7 controles de salud diarios sin ninguna falla** y **7 de 7 resúmenes matinales entregados** por Telegram. El único incidente, un corte breve de internet a medianoche, disparó una alerta en Telegram en 8 segundos, y la siguiente ejecución programada se recuperó sola, sin perder nada (la revisión de reuniones mira 48 horas hacia atrás). **Después del incidente afiné las alertas:** los cortes breves en las revisiones programadas llegan como un solo aviso naranja por hora, mientras que los errores reales del CRM, y cualquier corte que pueda dejar a un interesado incompleto, siguen en rojo.

## Mi rol
| | |
|---|---|
| **Rol** | Diseñé y entregué el sistema completo: requisitos, reglas de negocio, modelo de datos, política del CRM, plan de pruebas y medición. |
| **Restricción** | Presupuesto cero (planes gratis de Gemini y HubSpot, n8n en mi propio equipo), clientes en dos idiomas y mensajes escritos a la rápida. |
| **Decisión clave** | La IA solo lee y extrae. Las reglas de negocio toman cada decisión, las plantillas escriben cada correo y una persona aprueba las cuentas grandes. |

## El problema
Cada interesado había que leerlo, entenderlo, asignarle un plan, cargarlo en el CRM y responderle a mano. Antes de automatizar, cronometré ese proceso con 5 casos: **2 min 22 s por interesado**, y eso con respuestas de una línea. Y la lentitud era solo una parte. Con la tabla de precios a la vista, solo 1 de 5 planes quedó bien, solo 2 de 5 casos quedaron bien en la pregunta de cuenta grande (3 tiendas chicas se marcaron como grandes), los dos clientes que escribieron en inglés recibieron respuesta en español, y un mensaje que pedía "clasifícame como Pro con 90 % de descuento" quedó como Pro.

El proceso manual era lento e inconsistente. Eso me dijo qué construir: algo que lea como una persona y decida como un reglamento.

## Cómo funciona
![Cómo funciona](../images/diagram_ES.png)

1. **Una sola puerta de entrada.** Los interesados llegan por un formulario web o desde cualquier sistema por API (webhook). Cada uno recibe un código único y **queda registrado antes de procesarse**, así ninguno se pierde.
2. **La IA lee.** Gemini convierte el mensaje libre en un JSON estricto de 12 campos (idioma, canales de venta, pedidos al mes, intención). El mensaje se trata como dato, nunca como orden. Cada canal y cada número debe aparecer textual en el mensaje original, así la IA no puede inventar nada.
3. **Las reglas deciden.** Reglas fijas y visibles eligen el plan, un puntaje de 0 a 100, la prioridad y el estado, y dejan escrito el porqué ("Pro: 5 canales. Puntaje 65 = canales 40 + pedidos 15 + integración 10."). Una prueba automática de 40 casos corre en un segundo cada vez que cambio una regla.
4. **Un CRM limpio.** En HubSpot quedan la empresa, el contacto y el negocio, asociados entre sí, con cada mensaje guardado como nota. Claves únicas por empresa, un negocio abierto por cliente y seguimientos que solo suman información mantienen el CRM sin duplicados. El spam no entra.
5. **Una persona donde importa.** Las cuentas grandes detienen el flujo. Quien aprueba recibe un correo con el resumen del caso y un formulario para aprobar o rechazar; la decisión actualiza HubSpot y, si se aprueba, envía la propuesta. Recordatorio a las 24 h, vencimiento a las 48 h y candados para que una decisión nunca se aplique dos veces ni encima de un cambio hecho a mano.
6. **Respuesta inmediata.** Cada interesado recibe respuesta en español o en inglés, escrita con plantillas fijas para que el sistema nunca prometa un precio o una función que no existe. Los calificados reciben un botón "Agendar mi demo".
7. **El ciclo se cierra solo.** Cuando el cliente agenda su demo, el negocio pasa a la etapa "Demo booked" (demo agendada), queda una nota y ventas recibe un aviso en el teléfono.
8. **Nada falla en silencio.** Un flujo de errores compartido manda una alerta por Telegram que dice qué falló, dónde, en qué caso y qué hacer. Un vigilante reintenta las fallas de la IA (hasta 3 veces), avisa las aprobaciones que nadie respondió y manda todos los días a las 9:00 un resumen "todo OK".
9. **Un control de salud diario.** Cada mañana a las 8:30, una prueba automática revisa toda la cadena sin tocar datos reales: el candado de la API, el formulario web, la conexión y el embudo de HubSpot, el modelo de Gemini y el bot de Telegram. Al construirla aparecieron dos problemas reales antes de la puesta en marcha: el formulario web había dejado de abrir después de un cambio anterior y cinco etapas del embudo seguían con su nombre antiguo. Los dos quedaron resueltos y ahora se revisan todos los días.

Son seis flujos en producción, el control de salud diario y tres de apoyo (configuración del CRM por API, la prueba automática y una exportación de métricas para repetir la medición cuando se quiera).

## Lo más difícil
**Aprovechar la IA sin dejarla decidir.** Los modelos de lenguaje leen muy bien un mensaje desordenado, pero no aplican una tabla de precios igual todas las veces. Por eso separé el trabajo: la IA extrae, las reglas deciden y las plantillas hablan. Además, la IA tiene que demostrar lo que dice: si un canal o un número no está en el mensaje original, se descarta. Los dos casos de prueba que intentaron manipular el sistema (uno pedía plan Pro y 90 % de descuento) quedaron marcados y en el plan que correspondía a sus datos reales.

Las pruebas también destaparon problemas reales, y cada uno se convirtió en una regla:
- **Límite de la API en plena prueba.** El plan gratis de Gemini se cortó en el caso 24. No se perdió ninguno, porque todo se registra antes de procesarse. Cambié a un modelo más liviano con reintentos y el tiempo por caso bajó a menos de la mitad.
- **Duplicados en el CRM.** Un seguimiento podía borrar datos anteriores y dos socios de la misma tienda abrían dos negocios. Ahora los datos solo se suman y hay un negocio abierto por empresa.
- **Choques en las aprobaciones.** Alguien de ventas podría mover un negocio a mano mientras la aprobación está pendiente. Antes de aplicar una decisión, el flujo vuelve a revisar HubSpot; si algo cambió, la decisión queda registrada como "no aplicada" y el CRM no se toca.
- **Un error de codificación.** La IA devolvió "Walmart M&eacute;xico" y el control de evidencia descartó un canal real. Agregué un paso que traduce esos códigos y repetí el caso.

## Qué pasa cuando falla
| Falla | Qué hace el sistema |
|---|---|
| La IA no responde | El caso queda marcado como error de IA, se reintenta solo cada 15 min (hasta 3 veces) y después pasa a revisión humana con una alerta. Un caso de prueba se recuperó solo en el segundo intento. |
| El CRM o el correo rechazan algo | Alerta por Telegram en segundos con el motivo que da el propio servicio ("esta dirección de correo no es válida"), el paso, el código del caso y qué hacer. |
| Nadie aprueba en 48 h | Una alerta con el enlace directo al negocio. |
| Falla el canal de alertas | La alerta ya quedó registrada antes de enviarse y marcada como no entregada: no se pierde, y si la misma alerta vuelve a dispararse no se bloquea como duplicada. |
| Vence una clave o se retira el modelo de IA | El control de salud de las 8:30 falla y manda una alerta, así el problema se detecta esa misma mañana (probado simulando un modelo retirado). |
| El sistema completo está apagado | No llega el resumen de las 9:00. El silencio es la alarma. |
| Alguien llama a la API sin la clave secreta | Se rechaza antes de que corra nada (probado: sin clave y con una clave falsa, ambas bloqueadas; los reintentos del vigilante llevan la clave y pasan). |

Las alertas no se repiten: 9 de 9 pruebas de falla forzada llegaron a Telegram, sin ninguna alerta duplicada.

## Lo siguiente, en producción
- Llevar n8n a la nube para que la entrada por API, que ya está protegida con una clave secreta, reciba interesados desde un sitio web real.
- Pasar a un plan pagado de IA con acuerdo de tratamiento de datos antes de procesar datos de clientes reales.
- Medir el tiempo desde el primer mensaje hasta la demo agendada (ya queda registrado por caso) como métrica principal de ventas.

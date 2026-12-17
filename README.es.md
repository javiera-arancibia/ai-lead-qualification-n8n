# Calificación de interesados con IA para un SaaS B2B · n8n + Gemini + HubSpot

**Cada interesado que llega lo lee la IA, lo califican reglas de negocio fijas, queda en HubSpot y recibe respuesta en su propio idioma en 13,5 segundos de mediana. Las cuentas grandes esperan una aprobación humana rápida desde el correo.**

![n8n](https://img.shields.io/badge/n8n-self--hosted-EA4B71) ![HubSpot](https://img.shields.io/badge/HubSpot-CRM-FF7A59) ![Gemini API](https://img.shields.io/badge/Gemini-API-4285F4) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

**▶️ [Mira la demo de 85 segundos](https://youtu.be/TfwFwlz-QSA)** · 📄 [Caso de estudio completo](case-study/CASO_ESTUDIO_ES.md) · [Read in English](README.md)

![Dashboard de resultados](images/dashboard_results.png)

## Resultados

Medidos con 40 interesados de prueba realistas, enviados de punta a punta por el sistema en funcionamiento y comparados con respuestas correctas escritas antes de construirlo. El proceso manual se cronometró con 5 interesados antes de automatizar nada.

| | A mano (cronometrado) | Con el sistema |
|---|---|---|
| Tiempo por interesado | 2 min 22 s | **13,5 s de mediana** hasta la respuesta en la bandeja (P95: 22 s) |
| Plan correcto sugerido | 1 de 5 | **33 de 34 (97 %)** |
| Cuenta grande bien clasificada | 2 de 5 | **34 de 34** (las 7 cuentas grandes detectadas, 0 falsas alarmas) |
| Respuesta en el idioma del interesado | 3 de 5 | **36 de 36** |
| Interesados perdidos · duplicados en el CRM | sin control | **0 · 0** |
| Una semana funcionando solo | no aplica | **950 ejecuciones automáticas · 7 controles de salud, 0 fallas · 1 corte de internet, recuperado solo** |
| Costo mensual de herramientas | no aplica | **USD 0** (planes gratuitos + n8n propio) |

Cómo se reparten los 40 interesados de prueba: 4 eran spam y se bloquearon antes de responder (36 respuestas), y 2 eran seguimientos de contactos que ya estaban en el CRM, así que la exactitud de plan y de cuenta grande se mide sobre 34 interesados únicos. 33 de los 40 se resolvieron sin intervención humana; los otros 7 eran las cuentas grandes, pausadas a propósito para su aprobación.

## Cómo funciona

![Cómo funciona](images/diagram_ES.png)

**La IA extrae, las reglas deciden y las plantillas hablan.** Gemini solo convierte el mensaje libre en un JSON estricto. Reglas fijas y visibles eligen el plan, el puntaje y la prioridad, y plantillas fijas escriben cada correo, así el sistema nunca promete un precio o una función que no existe.

- **IA con candados.** Salida estructurada, el mensaje tratado como dato y nunca como instrucción, y cada canal o número comprobado palabra por palabra contra el texto original. Los dos intentos de manipulación del set de prueba (uno pedía Pro con 90 % de descuento) quedaron marcados y en el plan que correspondía a sus datos reales.
- **Un CRM limpio en HubSpot gratuito.** Claves únicas de empresa, un solo negocio abierto por cliente y seguimientos que solo suman información: cero duplicados en toda la prueba.
- **Una persona donde importa.** Las cuentas grandes pausan el flujo hasta que alguien aprueba desde un correo. Los candados aseguran que una decisión nunca se aplique dos veces ni encima de un cambio manual en el CRM.
- **Nada falla en silencio.** Cada interesado se registra antes de procesarse. Las fallas llegan a Telegram en segundos con qué falló, dónde, qué interesado y qué hacer. Un vigilante reintenta los errores de IA, un resumen a las 9:00 confirma que el sistema está vivo y un control de salud a las 8:30 prueba toda la cadena cada mañana.

## Mi rol y decisiones clave

- **Rol**: Diseñé y entregué el sistema de punta a punta: requisitos, reglas de negocio, modelo de datos, política del CRM, plan de pruebas y medición.
- **Restricción**: Presupuesto USD 0, interesados en español e inglés y mensajes libres y desordenados.
- **Decisión clave**: Usar la IA solo donde es fuerte (leer) y dejar cada decisión de negocio en reglas que se pueden auditar y probar. Una prueba de regresión aparte, de 40 casos, revisa el motor de reglas en un segundo, sin llamar a la IA, después de cada cambio de reglas.

## Confiabilidad: una semana sin supervisión

Del 10 al 16 de diciembre de 2026 el sistema corrió sin que nadie lo tocara: **950 ejecuciones automáticas, 7 controles de salud diarios sin ninguna falla y 7 de 7 resúmenes matinales entregados.** El único incidente fue un corte breve de internet a medianoche. Disparó una alerta en Telegram en 8 segundos, y la siguiente ejecución programada se recuperó sola, sin perder nada, porque la revisión de reuniones mira 48 horas hacia atrás.

**Después del incidente afiné las alertas.** Los cortes breves en las revisiones programadas llegan como un solo aviso naranja por hora, mientras que los errores reales del CRM, y cualquier corte que pueda dejar a un interesado incompleto, siguen en rojo. Una alerta que Telegram no pudo entregar ya no se bloquea como duplicada cuando vuelve a dispararse.

**El flujo principal en n8n** (entrada, extracción con IA, reglas, HubSpot, aprobación y respuesta):

![Flujo principal](images/n8n_main_workflow.png)

| Control de salud diario: 12 de 12 PASS | Negocio de HubSpot movido solo a "Demo booked" |
|---|---|
| ![Control de salud 12 de 12](images/health_check_12_of_12.png) | ![Negocio en Demo booked](images/hubspot_deal_demo_booked.jpg) |

**Aviso en Telegram** que recibe ventas cuando se agenda la demo:

<img src="images/telegram_demo_booked.jpg" alt="Aviso de demo agendada en Telegram" width="640">

*Haz clic en cualquier captura para verla en tamaño completo.*

## Despliegue y paso a producción

El sistema y su semana de prueba corrieron en n8n propio (Docker en macOS) para mantener la infraestructura en USD 0 al mes. Las ejecuciones programadas se pausan mientras el equipo duerme y se reanudan solas, también después de un reinicio. Los flujos están exportados como plantillas JSON portables con marcadores, listas para funcionar 24/7 en un VPS Linux o en n8n Cloud. Antes de manejar datos reales de clientes, los siguientes pasos serían un plan de IA pagado con acuerdo de tratamiento de datos y una entrada pública con HTTPS (la API ya está protegida con una llave secreta).

## Qué hay en este repositorio

```
├── README.md / README.es.md   Esta página, en inglés y en español
├── LICENSE                    MIT
├── case-study/                Caso de estudio completo (EN + ES): problema, diseño, pruebas y manejo de fallas
├── workflows/                 8 plantillas de flujos de n8n + guía de importación (sin credenciales ni datos personales)
├── metrics/                   Resultados de la prueba con 40 interesados, tal como los registró el sistema
└── images/                    Dashboard, diagramas y capturas
```

## Para usarlo

1. Instala n8n (propio o en la nube).
2. Crea las credenciales y las dos tablas de datos que indica [workflows/IMPORT_GUIDE.md](workflows/IMPORT_GUIDE.md) (en inglés).
3. Importa los 8 archivos JSON en el orden indicado y reemplaza los marcadores (IDs de etapas de HubSpot, chat de Telegram, correo de envío).
4. Deja el modo de prueba activado y envía un interesado de prueba (con tu dirección de n8n y tu llave):

```bash
curl -X POST https://TU-SERVIDOR-N8N/webhook/stockelo/interesados \
  -H "X-Stockelo-Key: TU_LLAVE_SECRETA" -H "Content-Type: application/json" \
  -d '{"name":"Ana Prueba","email":"ana@example.com","company":"Tienda Prueba","website":"tiendaprueba.example","message":"Vendemos en Shopify y Mercado Libre, unos 800 pedidos al mes."}'
```

5. Corre el control de salud: todas las filas deberían decir PASS.

---

**Diseñado y construido por Javiera Arancibia** · Automatización y Operaciones con IA · [Perfil de GitHub](https://github.com/javiera-arancibia)

Abierta a roles remotos en Operaciones con IA, Automatización y RevOps.

Stockelo es una empresa demo de SaaS B2B que diseñé para construir su operación comercial completa de punta a punta, con herramientas reales, APIs reales y una medición del proceso manual.

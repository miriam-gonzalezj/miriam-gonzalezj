# Hi, I'm Miriam González Jaimes 👋

Developer (Java, Python, SQL) with experience on the business side. I build small, focused products
that solve a real problem, and I test them by using them every day.

*[Leer en español](#hola-soy-miriam-gonzález-jaimes-)*

---

## 🔔 TargetBell

**Price alerts in Mexican pesos for US stocks**, for people in Mexico with a day job who invest on
their own through the Mexican market (SIC) and already know the price they want.

> **No recommendations, no analysis: just your alerts, when they hit.**

<p align="center">
  <img src="screens.jpg" width="900" alt="TargetBell: sign in with GitHub, the alert list, a percentage alert, and the alert arriving in Telegram">
</p>

**What it does**
- Set alerts from your phone: by target price (in pesos or dollars) or by % move, compared with the
  previous close or with the recent high or low.
- Every 30 minutes during market hours, a job on GitHub Actions checks the prices.
- When an alert is met, a Telegram message arrives, at most once a day per alert.

**Highlights**
- Sign in with an 8-letter code (GitHub device flow): no passwords or secrets in the app; tokens
  renew by themselves and are encrypted with the Android Keystore.
- Never overwrites someone else's change: edits made elsewhere are detected and reloaded.
- An update cannot erase your alerts: they live in Git, with the history of every change.
- The same validation rules in the app (Java) and the price checker (Python), tested against both.
- 79 automated tests for the logic. First version built in under 4 hours; version 2.0 added
  percentage alerts from real use.

**Tech:** Java · Android (Material 3, ViewModel, Navigation) · GitHub REST API and OAuth device flow ·
GitHub Actions · Python · Telegram Bot API · JUnit

**How I built it:** I defined the problem and the requirements and directed an AI coding assistant
(Claude), which proposed the design for my approval, wrote the code and ran the tests. I set up the
infrastructure, tested on my phone and made the product decisions.

*The source code is private. I am happy to walk through it in an interview.*

---

## Hola, soy Miriam González Jaimes 👋

Desarrolladora (Java, Python, SQL) con experiencia del lado del negocio. Construyo productos
pequeños y enfocados que resuelven un problema real, y los pruebo usándolos todos los días.

## 🔔 TargetBell

**Alertas de precio en pesos para acciones de Estados Unidos**, para personas en México que trabajan
todo el día, invierten por su cuenta a través del mercado mexicano (SIC) y ya saben a qué precio
quieren comprar o vender.

> **Sin recomendaciones ni análisis: solo tus alertas, cuando llegan.**

<p align="center">
  <img src="screens.es.jpg" width="900" alt="TargetBell: conexión con GitHub, la lista de alertas, una alerta por porcentaje, y el aviso llegando a Telegram">
</p>

**Qué hace**
- Pones tus alertas desde el teléfono: por precio objetivo (en pesos o dólares) o por movimiento en
  %, comparado con el cierre anterior o con el máximo o mínimo reciente.
- Cada 30 minutos en horario de bolsa, un proceso en GitHub Actions revisa los precios.
- Cuando se cumple una alerta, llega un mensaje por Telegram, máximo una vez al día por alerta.

**Lo más destacado**
- Te conectas con un código de 8 letras (flujo de dispositivo de GitHub): sin contraseñas ni secretos
  en la app; las llaves se renuevan solas y se cifran con el Keystore de Android.
- Nunca sobrescribe el cambio de alguien más: si el archivo cambió en otro lado, lo detecta y recarga.
- Una actualización no puede borrar tus alertas: viven en Git, con el historial de cada cambio.
- Las mismas reglas de validación en la app (Java) y en el revisor de precios (Python), probadas
  contra los dos.
- 79 pruebas automáticas de la lógica. Primera versión en menos de 4 horas; la versión 2.0 agregó
  alertas por porcentaje a partir del uso real.

**Tecnologías:** Java · Android (Material 3, ViewModel, Navigation) · API REST de GitHub y flujo de
dispositivo OAuth · GitHub Actions · Python · API de bots de Telegram · JUnit

**Cómo lo construí:** definí el problema y los requisitos y dirigí a un asistente de programación con
IA (Claude), que me propuso el diseño para mi aprobación, escribió el código y corrió las pruebas.
Yo configuré la infraestructura, probé en mi teléfono y tomé las decisiones de producto.

*El código fuente es privado. Con gusto lo explico en una entrevista.*

---

© 2026 Miriam González Jaimes. All rights reserved. / Todos los derechos reservados.

# Rimay: traductor de Lengua de Señas Ecuatoriana

Rimay traduce frases de Lengua de Señas Ecuatoriana (LSEC) a texto y voz con visión por computadora, para que una persona sorda y una oyente puedan conversar sin intérprete.
Fue mi proyecto de titulación en el Instituto Superior Tecnológico del Azuay (julio a septiembre de 2026), aprobado con nota sobresaliente en septiembre de 2026.

> Este repositorio es una vitrina pública. El código fuente vive en repositorios privados de la organización del proyecto.

## Demo en video

[![Demo de Rimay: traducción de LSEC en vivo en una sala virtual](docs/demo-video.jpg)](https://youtu.be/5SCnO027rN4)

Traducción en vivo en la sala virtual, estudio de captura, modelo de IA y panel de administración (2:25). Los rostros y los datos personales están difuminados.

## Capturas

> Las capturas son de un entorno local con datos de prueba (usuarios y conversaciones ficticios). En ellas el reconocimiento de señas aparece **pausado** porque el modelo entrenado no está incluido en los repositorios. La "cámara" muestra dibujos de manos o la escena de prueba del emulador, no a personas reales.

| Inicio de sesión | Panel principal | Sala virtual |
| --- | --- | --- |
| <img src="docs/web-login.png" width="280"> | <img src="docs/web-panel.png" width="280"> | <img src="docs/web-sala-virtual.png" width="280"> |

| Sala en vivo | Panel de administración | Vocabulario LSEC |
| --- | --- | --- |
| <img src="docs/web-sala-en-vivo.png" width="280"> | <img src="docs/admin-panel.png" width="280"> | <img src="docs/admin-vocabulario.png" width="280"> |

| Móvil: bienvenida | Móvil: inicio | Móvil: Modo Portátil |
| --- | --- | --- |
| <img src="docs/movil-bienvenida.png" width="200"> | <img src="docs/movil-inicio.png" width="200"> | <img src="docs/movil-modo-portatil.png" width="200"> |

## Qué hace

- Reconoce frases de uso común en LSEC a partir de los puntos de referencia de las manos (MediaPipe), sin guardar video de la persona. El objetivo del proyecto fue un dataset de al menos 30 frases, tomando como referencia el diccionario de frases comunes del CONADIS.
- **Modo Portátil (móvil):** una persona traduce desde su teléfono.
- **Sala virtual (web y móvil):** dos personas conversan en tiempo real con video (WebRTC), chat y mensajes por WebSocket; una se comunica por señas y la otra por voz.
- **Panel de administración:** usuarios e invitaciones, vocabulario por categorías, estudio de captura de muestras con recorte de video, estado del modelo de IA y reportes.

## Arquitectura

Arquitectura de servicios independientes: backend en Spring Boot y servicio de IA en Python, desplegados en contenedores con Docker Compose. Si el servicio de IA falla, el resto del sistema sigue funcionando.

```mermaid
flowchart LR
    W[Web Angular] --> B[Backend Spring Boot]
    M[App Flutter] --> B
    B --> DB[(PostgreSQL)]
    B --> S[(MinIO: muestras y modelos)]
    B --> IA[Rimay-IA: Python + MediaPipe + TensorFlow]
```

**Stack:** Java 21 · Spring Boot 4.1 · PostgreSQL · MinIO · WebSocket/WebRTC · Angular 21 · Flutter 3.44 · Python 3.11 · MediaPipe 0.10.8 · TensorFlow 2.15 · Docker Compose

Se despliega con Docker Compose y Cloudflare Tunnel en mi servidor.

## Mi rol

Tuve la idea original y fui **Scrum Master** de un equipo de 3 personas. Me encargué del **backend en Java/Spring Boot**:

- APIs REST e inicio de sesión con Google y con correo (JWT).
- Integración con el servicio de IA en Python.
- Salas en tiempo real por WebSocket.
- Almacenamiento de muestras y modelos en MinIO, y despliegue con Docker Compose y Cloudflare Tunnel en mi servidor.
- Menos falsos positivos del reconocimiento: un filtro de presencia de manos en el servicio de IA y la deduplicación de señas sostenidas en el backend.

## Equipo

Equipo de 3 personas:

- Yo: Scrum Master y desarrollo del backend.
- Una persona en la app móvil con Flutter.
- Una persona en la IA con Python y MediaPipe.

## Próximos pasos

- Pasar del reconocimiento de frases aisladas al reconocimiento continuo.
- Llevarlo a un piloto institucional.

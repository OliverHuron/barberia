# Contexto del proyecto: Sistema de barbería

Sistema de citas para una barbería en **México** (zona horaria `America/Mexico_City`).

## Objetivo

1. **Página de reservas**: los clientes eligen servicio, barbero, día y hora.
2. **Panel de administración**: el dueño ve sus citas pendientes y las confirma o cancela.
3. **Bot de WhatsApp (chat)**: contesta mensajes y agenda citas dentro del chat. También entiende notas de voz.
4. **Bot de llamadas por WhatsApp**: contesta llamadas de WhatsApp con voz.

## Reglas y decisiones

- **El bot solo responde y nunca inicia** conversaciones ni llamadas. Con WhatsApp Cloud API, contestar dentro de la ventana de 24 h es gratis.
  - Si la cita se agenda en el chat, se confirma ahí mismo.
  - Si se agenda en la web, se confirma en pantalla y, opcionalmente, por correo. No se usa WhatsApp.
  - No hay recordatorios salientes por WhatsApp. Si se quieren, irán por correo.
- **Barberos**: número variable. Se agregan desde el panel y cada uno tiene su agenda.
- **Costo mínimo y sin riesgo de deudas**:
  - Nada de nubes que cobran por uso (Azure, AWS, Google Cloud).
  - El VPS es de precio fijo mensual, pagado de preferencia con PayPal.
  - La API de Claude va con saldo prepagado **sin recarga automática**.
- **Producción en un VPS sin GPU**, de 4–8 vCPU y 8–16 GB de RAM, ubicado en CDMX o Texas. Candidatos: Vultr, Hetzner, Contabo.
- La PC del desarrollador (con GPU RTX 4070 Super) **solo se usa para desarrollo y pruebas**, no queda encendida todo el día.

## Arquitectura de voz (llamadas)

```
Llamada WhatsApp → Pipecat → faster-whisper → Claude Haiku 5.5 → Piper/Kokoro → Cliente
                   (orquesta)  (voz a texto)    (entiende)          (texto a voz)
```

| Pieza | Elección | Alternativa |
|---|---|---|
| Orquestación | Pipecat (open source) | — |
| Voz a texto | faster-whisper "small" int8 en CPU | Groq (Whisper, gratis y sin tarjeta) |
| Inteligencia | Claude Haiku 5.5 (`claude-haiku-5-5`) | Groq (gratis) |
| Texto a voz | Piper o Kokoro en CPU | VoiceStudio, solo con GPU (ver nota) |

- La API de Claude **no procesa audio**: recibe texto, imágenes y PDFs y responde con texto. Por eso hacen falta piezas aparte para voz a texto y texto a voz.
- Latencia esperada en un VPS con CPU: ~1.5–3 s por respuesta. Se pueden usar muletillas ("mmm, déjame ver…") para disimularla.
- **VoiceStudio** (`debpalash/VoiceStudio`) tiene API compatible con ElevenLabs y OpenAI, y transcribe y habla. Pero sin GPU es lento para llamadas en vivo, y su voz por defecto (OmniVoice) es **no comercial (CC-BY-NC)**. No se usa en producción con esa voz.

## Stack web (planeado)

- Next.js en Vercel (plan gratis) para la página de reservas, el panel y el webhook de WhatsApp.
- Supabase (plan gratis) para la base de datos y el login.
- WhatsApp Cloud API de Meta: necesita un número exclusivo para el bot.

## Costos estimados

| Concepto | Costo |
|---|---|
| WhatsApp (solo responder) | $0 |
| Claude Haiku 5.5 | ~$0.004 USD por conversación, ~$2–5 USD/mes |
| VPS | ~$10–25 USD/mes |
| Web y base de datos | $0 |

## Fases

1. Prueba de voz local: micrófono → bot → voz, simulando las condiciones del VPS (solo CPU).
2. Página de reservas y panel de citas.
3. Bot de WhatsApp por chat, con notas de voz.
4. Llamadas de WhatsApp en el VPS.

## Pendiente de confirmar

- Servicios (duración y precio en MXN) y horario de atención.
- Si se usa Claude con saldo prepagado o Groq gratis para las pruebas.
- Versión de Python instalada.

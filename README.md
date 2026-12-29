# Automatización de Registro (Panadería) — n8n

Flujo automatizado que recibe datos de clientes vía **Webhook (`POST`)**, los prepara/normaliza (`Edit Fields`), los registra en **Google Sheets** y envía una confirmación en **HTML** por **Gmail**.

## Demo en video
[![Demo del flujo en n8n](https://img.youtube.com/vi/0iNei21xxl8/0.jpg)](https://youtu.be/0iNei21xxl8)

> Enlace directo: https://youtu.be/0iNei21xxl8

## Arquitectura del flujo
`Webhook (POST)` → `Edit Fields` → `Google Sheets (Append / Append or Update Row)` → `Gmail (HTML)`

## Estructura del repositorio
- `workflow.json`: Flujo exportado de n8n (sin credenciales ni datos sensibles).
- `data_prueba.http`: Peticiones de prueba para VS Code (**REST Client**).
- `template_correo.html`: Plantilla HTML responsiva para la confirmación de la panadería.
- `README.md`: Documentación del proyecto.

## Cómo probarlo en local
1. Importa `workflow.json` en tu instancia local de n8n (`http://localhost:5678`) y configura tus credenciales de Google Sheets y Gmail.
2. Verifica que el nodo **Webhook** esté en método `POST` y copia su URL de prueba (`/webhook-test/...`).
3. Abre `data_prueba.http` en VS Code con **REST Client**, ajusta la ruta si hace falta y haz clic en **Send Request**.
4. Revisa:
   - La fila agregada/actualizada en Google Sheets (`archivo_prueba` → `Hoja 1`).
   - El correo HTML recibido en Gmail.

## Mejoras pensadas para producción
- **Seguridad:** autenticación por header / API Key o firma HMAC en el webhook.
- **Validación:** verificar campos obligatorios y tipos de datos (por ejemplo, `membresia`) antes de escribir en Sheets.
- **Idempotencia y errores:** evitar duplicados ante reintentos y conectar un flujo de manejo de errores/alertas.

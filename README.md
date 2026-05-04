# ORIGINALS — Web (Catálogo + WhatsApp)

Sitio web de ORIGINALS basado en `PLANNING/system.md` y la KB.

## Qué incluye

- Tabs: `Consumidor` / `Distribuidores`
- Subtabs por línea: `Noche` / `Día`
- Carrito (consumidor) y lista de cotización (distribuidores)
- Age gate simple para `Noche`
- CTA que abre WhatsApp con el mensaje prellenado (plantillas de `system.md`)

## Correr en local

```bash
cd originals-web
npm install
npm run dev
```

Luego abrí el URL que te muestre la terminal.

## Build

```bash
cd originals-web
npm run build
npm run preview
```

## Configurar número de WhatsApp

Por defecto se abre `wa.me` sin número para que el usuario elija el chat.

Si querés forzar un número fijo, ajustá `buildWhatsAppUrl()` en `src/lib/whatsapp.ts`.

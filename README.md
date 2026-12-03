# Enredadas by Dennis Serrano

Landing page en español para un salón de belleza en Colotlán, Jalisco (uñas, pedicura, cejas, pestañas, maquillaje y peinado).

- `index.html`: la página completa (HTML, CSS y JS en un solo archivo). Reservas por WhatsApp con enlace para agregar la cita al calendario.
- `images/`: fotos de referencia de Unsplash (ver `CREDITS.md`); reemplazar por fotos reales.
- Número de WhatsApp de la clienta: 3330430994 (cambiar en 5 lugares si cambia: constante `WHATSAPP`, enlaces `wa.me`, texto visible y schema JSON-LD).
- Probar en local: `python3 -m http.server 8080` dentro de la carpeta y abrir http://localhost:8080

## Estado (2 dic 2026)

- Probado en local el flujo de reserva (mensaje de WhatsApp y evento de calendario) en escritorio y móvil.
- Repo de GitHub: pendiente. No se pudo crear desde la sesión; falta crear un repo vacío `enredadas-landing` y subirlo.

## Pendientes antes de publicar

- Horarios reales (los actuales son provisionales).
- Fotos reales en la galería (ahora son ilustraciones).
- Revisar precios (son estimados, no verificados para Colotlán).
- Agregar URL final y horarios al schema JSON-LD.
- Elegir hosting (recomendado: Cloudflare Pages, subida directa).

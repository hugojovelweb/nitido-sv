# ADR-010: Carpeta `public/media`, redes oficiales y versión de Node

## Contexto (dic 2026)
En producción (nitido-sv.com, Hostinger) recargar `/portfolio` devolvía **403**, el sitio mostraba una versión vieja y Facebook/TikTok no
funcionaban. Diagnóstico sobre el código fuente del cliente:
1. Existía la carpeta `public/portfolio` (fotos) y la **ruta** `/portfolio`. En Apache, una carpeta real sin `index.html` responde 403 y el
   `.htaccess` ("si es archivo o carpeta, servir tal cual") no dejaba que `index.html` atendiera la ruta. Solo falla al recargar o abrir el enlace
   directo; navegar desde el menú no pide nada al servidor. Reproducido con una simulación de las reglas del `.htaccess`: estructura vieja 403, nueva 200.
2. `socials` usaba `brand.facebookLink` y `brand.tiktokLink`, que nunca se habían definido (enlaces vacíos).
3. El proyecto no declaraba versión de Node y Vite 8 exige Node 20.19+ / 22.12+ (un build con Node viejo falla y el sitio conserva la versión anterior).

## Decisiones
- Fotos y videos del portfolio: `public/portfolio` → **`public/media`** (rutas `/media/...`). **Regla:** ninguna carpeta o archivo de `public/` puede
  llamarse igual que una ruta de la web (`nosotros`, `servicios`, `portfolio`, `contacto`). No se modificó el `.htaccess`.
- **Redes oficiales** (entregadas por el cliente, no cambiar sin pedido expreso): Instagram `https://instagram.com/nitido_sv`,
  WhatsApp `https://wa.me/50360545650`, Facebook `https://www.facebook.com/p/Somos-N%C3%ADtido-61590782341968/`, TikTok `https://www.tiktok.com/@nitido_sv`.
  Viven en `brand` (content.js) y se repiten en `sameAs` de `index.html`. YouTube, LinkedIn y X quedan fuera hasta que el cliente las confirme.
- Node: `engines.node >= 22.12.0` en `package.json` y `.nvmrc` con `22`. **Además** hay que elegir Node 22 en la configuración de Hostinger.
- Proyecto limpio: se eliminaron `PortfolioReel`, `MediaSlot`, `Services.jsx` y `src/assets` (restos de versiones anteriores que reaparecían al copiar zips encima).
- Footer oficial (ADR-008) sin cambios; respeta `sello-footer` salvo que "Hugo Jovel Web" no va en negrita (pendiente de confirmar con el cliente).

## Consecuencias
- Las URLs de fotos cambian a `/media/...` (no había enlaces externos a las anteriores).
- El `sitemap.xml` no cambia (lista rutas, no fotos).

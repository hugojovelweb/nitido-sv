# Plan de publicación y próximos pasos (actualizado 2026-12-17)

## A. Publicar hoy (en orden)

**0. Seguro antes de tocar nada** (en tu carpeta ACTUAL, la vieja):
```bash
cd ~/Projects/nitido-landing
git status -sb            # anota si dice [ahead N] o [behind N]
git fetch origin
git log --oneline -3
git tag pre-limpieza-2026-12-17
git push origin pre-limpieza-2026-12-17
```
Si `git status -sb` dice **behind** (atrasado), NO sigas: pega la salida. Si en GitHub hay una pull request abierta de Hostinger para
"vite 8.3.3", ciérrala sin fusionar (esta versión ya trae vite 8.3.6).

**1. Cambiar a la carpeta limpia conservando el historial:**
```bash
cd ~/Projects
mv nitido-landing nitido-landing-OLD
unzip ~/Downloads/nitido-landing.zip -d ~/Projects      # crea nitido-landing/
mv nitido-landing-OLD/.git nitido-landing/.git
cp nitido-landing-OLD/.env nitido-landing/ 2>/dev/null   # solo si tenías un .env
cd nitido-landing
nvm use 22 2>/dev/null; node -v                          # debe ser 22.12 o superior
npm ci && npm run build                                  # debe terminar sin errores
git status -s                                            # revisa la lista antes de confirmar
```

**2. Cuatro commits** (Conventional Commits, como pide el proyecto):
```bash
# Commit 1: limpieza de restos de versiones anteriores
git add -A src/assets src/components/sections/PortfolioReel.jsx src/components/sections/Services.jsx src/components/ui/MediaSlot.jsx
git commit -m "chore: eliminar archivos obsoletos de versiones anteriores"

# Commit 2: versión de Node
git add package.json package-lock.json .nvmrc
git commit -m "chore(node): fijar Node >=22.12 y sincronizar package-lock"

# Commit 3: la corrección (403 + redes oficiales)
git add -A public src/data/content.js src/pages/PortfolioCategory.jsx index.html
git commit -m "fix(portfolio): mover fotos a public/media (evita 403 en /portfolio) y definir enlaces oficiales de Facebook y TikTok"

# Commit 4: documentación
git add -A docs skills README.md
git commit -m "docs: ADR-010, plan de publicación y changelog"

git status -sb    # debe quedar limpio; si sobra algo, pégame la lista
git push origin main
```
(`content.js` junta dos cambios —rutas de fotos y redes— por eso van en el mismo commit.)

## B. Después de publicar
1. Hostinger → **Deployments**: debe aparecer un despliegue nuevo con el commit "docs: ADR-010…" y estado **exitoso**.
   Si falla, copia las últimas 20 líneas del registro.
2. Hostinger → configuración del sitio: **Node 22**, rama `main`, comando de build `npm run build`, carpeta de salida `dist`.
3. Vacía el caché de Hostinger (Purge/Clear cache).
4. Revisa con Ctrl+Shift+R: `nitido-sv.com/portfolio` (ya no 403), la 8.ª portada dice **Cobertura de eventos**, el pie y Contacto muestran
   Instagram, WhatsApp, Facebook y TikTok con enlace, y `/portfolio/gastronomicas` carga las fotos.
5. Si producción sigue vieja: necesito (a) qué dice `src/data/content.js` en GitHub, (b) estado y commit del último despliegue, (c) cómo publicas hoy.

## C. Volver atrás si algo sale mal
- Rápido: en Hostinger → Deployments, volver a desplegar el commit anterior.
- Con git: `git revert --no-edit HEAD~4..HEAD && git push origin main` (deshace los 4 commits; el sitio queda como antes).
- La etiqueta `pre-limpieza-2026-12-17` marca el punto exacto anterior.

## D. Estado de lo solicitado
| Tema | Estado |
|---|---|
| Landing multipágina, marca, SEO, accesibilidad, documentación, skill del proyecto | Hecho |
| Animaciones GSAP, intro con video de Design, logo con eslogan, logo compacto en barra/pie | Hecho |
| Portfolio por 10 categorías con página propia; Cobertura de eventos | Hecho (5 categorías sin fotos) |
| Footer oficial con firma de Hugo Jovel Web | Hecho (ver pregunta de la negrita) |
| Actualización de seguridad de Vite (0 vulnerabilidades) | Hecho |
| Corrección del 403, redes oficiales, Node fijo, carpeta limpia | Hecho (este paquete) |
| Producción desactualizada | Por diagnosticar tras publicar (sección B) |
| Formulario de contacto | **Solo simulado**: falta proveedor de correo |
| Contenido real: Nosotros, Reviews, fotos de dron/producto/publicitarias/cobertura, desarrollo web, exportación de Canva | Esperando al cliente |
| `<h1>` en /nosotros y /contacto | Por aprobar |
| Fuentes Anton/Poppins dentro del proyecto; logo en SVG; tipografía exacta; logotipo vigente vs brandboard | Pendiente |
| Skill compartida `nitido-web-platform`: valor `#5504eb` | Actualizar a mano en tu skill real (mi entorno no la guarda) |

## E. Próximos días
- **Día 2 — Verificar producción:** resultado de la sección B, Lighthouse (rendimiento, accesibilidad, SEO), vaciar caché si hace falta.
- **Día 3 — Contenido del cliente:** exportación de Canva (PDF + fotos sin texto), fotos para las 5 categorías vacías, texto de "Nosotros",
  reseñas reales, imagen de "Desarrollo web", confirmar "Dron Services". Se agregan solo en `content.js` y `public/media`.
- **Día 4 — Formulario real:** elegir proveedor (Formspree u otro), poner `VITE_FORM_ENDPOINT` en las variables de entorno de Hostinger, probar
  el envío. Decidir analítica y aviso de privacidad.
- **Día 5 — Pulido de marca y rendimiento:** fuentes dentro del proyecto, SVG del logo, `<h1>` faltantes, versión vertical del video de intro.
- **Después (Fase 2 en adelante):** blog, autenticación, panel, API (ver docs/roadmap.md).

## F. Reglas que no se rompen (skills `nitido-web-platform` y `sello-footer`)
Colores y tipografías del brandboard; logo solo con los archivos oficiales; footer oficial y redes oficiales sin cambios sin pedido expreso;
ninguna carpeta de `public/` con nombre de ruta; verificador de marca en 0 bloqueantes antes de cada entrega.

# Maison l'Estelle · Catálogo de proyecto

Catálogo web de presentación de un proyecto arquitectónico residencial: planos técnicos, planos ilustrados, renders interiores y renders exteriores, en el orden del proceso de diseño.

**Sitio en línea:** https://maison-lestelle.vercel.app

## Contenido

| Capítulo | Láminas |
|---|---|
| Planos técnicos | 11 (plantas, cortes y fachadas) |
| Planos ilustrados | 12 (incluye isométrico explotado) |
| Render interior | 6 (del material random color a la imagen final) |
| Render exterior | 6 (del random color a la imagen final) |

## Características

- **Sin framework ni proceso de compilación:** un solo `index.html` con CSS y JavaScript nativos.
- **Animaciones ligadas al scroll** (CSS `animation-timeline`), con respaldo para navegadores sin soporte.
- **Scroll con inercia** usando [Lenis](https://github.com/darkroomengineering/lenis); se carga en segundo plano.
- **Pantalla de carga:** una casa en SVG que se dibuja por secciones, con el porcentaje real de lo esencial.
- **Estados de carga:** vista previa borrosa y un brillo en movimiento mientras llega cada imagen.
- **Visor de láminas** con View Transitions, zoom (doble clic, rueda o pellizco) y desplazamiento.
- **Carga progresiva** en el visor: versión media al instante y luego el original, con barra de MB.
- **Modo ligero:** se activa con red 2G/3G o ahorro de datos, o si lo esencial tarda más de 4.5 s; en ese modo los originales solo se descargan a petición.
- **Celular:** carruseles con scroll-snap en lugar de cuadrícula.
- **Accesibilidad:** modo oscuro automático, contraste AA y respeto a "reducir movimiento".

## Imágenes

| Archivo | Uso |
|---|---|
| `img/cN-NN-s.webp` | Miniatura de 1600 px para tarjetas y portadas |
| `img/cN-NN.jpg` | Planos técnicos: JPG original, sin recomprimir |
| `img/cN-NN.webp` | Planos ilustrados y renders: WebP sin pérdida, idéntico píxel a píxel al PNG original |
| `img/hero.webp` | Portada optimizada |

## Ejecutar en local

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

Se sirve por HTTP, y no abriendo el archivo directo, para que el visor muestre el progreso de descarga.

## Publicación

Vercel publica cada cambio que se sube a la rama `main`. `vercel.json` define una caché de 7 días para `/img/`.

## Licencia

- **Código** (HTML, CSS y JavaScript): [MIT](LICENSE) © 2026 Miguel Angel Díaz Rivera.
- **Imágenes, planos, renders y el proyecto arquitectónico Maison l'Estelle:** © sus autores, todos los derechos reservados. Se publican con autorización como trabajo académico, solo para consulta. **No están cubiertos por la licencia MIT** y no pueden reutilizarse sin permiso de sus autores ([detalle](LICENSE-IMAGES.md)).

---

Diseño y desarrollo web: [Miguel Angel Díaz Rivera](https://portafolio-nine-livid-36.vercel.app/)

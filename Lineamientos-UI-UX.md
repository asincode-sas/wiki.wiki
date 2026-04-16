# Guía de diseño y estilos para la web moderna 
---

## Imágenes

Formatos válidos y recomendaciones

### SVG

Uso: iconos, logos, ilustraciones simples.

Ventajas: vectoriales (infinitamente escalables), livianos, faciles de manipular con CSS/JS.

Optimización: pasa siempre tus SVG por SVGO o similar.


### WebP / AVIF

Uso: fotografías, ilustraciones complejas, cuando quieras máxima compresión sin perder calidad.

AVIF ofrece aún mejor compresión, pero revisa compatibilidad de navegador.


### PNG

Uso: transparencias o gráficos con paleta limitada.

| Evita archivos excesivamente grandes; usa PNG-8 cuando puedas.


### JPEG

Uso: fotografías de alta complejidad donde no se necesita transparencia.

Ajusta calidad al 70–80 % para web.

Dimensiones y responsive

## Colores
Se estandarizará el formato OKLCH para definición de colores por sobre RGB(A), HEX y HSL, ya que tienen mejor contraste, mejor captura de tonos y es el formato que TailwindCSS 4 maneja actualmente.

```CSS
/* Agregando un color azul como acento */
--primary-accent: rgb(7, 109, 218); /* ❌ RGB(A) */
--primary-accent: #076dda; /* ❌ HEX */
--primary-accent: hsl(211, 94%, 44%); /* ❌ HSL */
--primary-accent: oklch(54.828% 0.18611 256.334); /* ✅ OKLCH */
```

> [!TIP]
> Visual Studio Code tiene un plugin "Color Picker" que cambia el formato de color al deseado por el usuario.

## Iconos SVG

No requieren dimensiones fijas: usa w-6 h-6 (Tailwind) o define en el elemento (width, height).


## Logos y branding

Desktop: ancho máximo ~200 px; para retina duplica el tamaño real en atributos y deja que CSS lo escale (width="400" height="100" + class="w-200px h-50px").


## Imágenes de contenido

- Desktop: ~1200–1920 px de ancho.

- Tableta: ~800–1024 px de ancho.

- Móvil: ~400–600 px de ancho.

Crea múltiples versiones (p. ej. 400w, 800w, 1200w) y configura srcset/sizes.


## Thumbnails

Proporción consistente (p. ej. 16:9, 4:3).

Ejemplo: 400×225 px para 16:9, 400×300 px para 4:3.

## Estructura y naming

```tree
/src
 └── assets
      └── images
           ├── icons      // SVG puros, un archivo por icono, kebab-case
           ├── logos      // SVG y PNG
           ├── photos     // JPG/WebP de contenido editorial
           └── illustrations // SVG/PNG/WebP de artwork
``` 

## Convenciones de nombre:

todo en kebab-case: user-avatar.svg, site-logo.svg, product-hero-800w.webp.

incluye al menos ancho o propósito en el nombre para distinguir versiones: hero-1920w.webp, hero-3840w@2x.webp.

## Carga y performance

### Lazy loading:

```html
<img src="photo.webp" alt="…" loading="lazy" decoding="async" width="800" height="450">
```

### <picture> + srcset:

```html
<picture>
  <source type="image/avif" srcset="hero-800.avif 800w, hero-1200.avif 1200w" sizes="(max-width: 768px) 100vw, 50vw">
  <source type="image/webp" srcset="hero-800.webp 800w, hero-1200.webp 1200w" sizes="(max-width: 768px) 100vw, 50vw">
  <img src="hero-1200.jpg" alt="Hero descriptivo" loading="lazy" width="1200" height="675" class="object-cover w-full">
</picture>
```

CDN & caching: sirve desde un CDN (Cloudflare, AWS CloudFront) con headers Cache-Control: public, max-age=31536000, immutable.

Minimizar repaints: define siempre width y height para evitar CLS (Cumulative Layout Shift).


## SEO y accesibilidad

- alt descriptivo: nunca vacío salvo imágenes puramente decorativas (alt="" + aria-hidden="true").

- title opcional: para añadir información extra en tooltips.

- Filenames semánticos: ayudan a Google Images (p. ej. blue-running-shoes-400w.webp en lugar de IMG_1234.webp).

- Sitemap de imágenes: incluye URLs y títulos en tu sitemap.xml para mejorar indexación.

- Carga prioritaria: imágenes above-the-fold pueden cargarse sin loading="lazy" para mejorar LCP.

## Integración con Tailwind

Clases utilitarias:

- objet / object-contain para control de recorte.

- bg-[url('/assets/images/bg.svg')] para fondos SVG vía Tailwind.

- Breakpoints para responsive: sm:, md:, lg: en clases de tamaño o w-[] dinámicas.

- Dark mode: si cambian imágenes entre light/dark, usa variantes:

```html
<img src="/logo-light.svg" class="dark:hidden" alt="…">
<img src="/logo-dark.svg" class="hidden dark:block" alt="…">
```

---


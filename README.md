# Servicio Renault Lutecia

Landing page oficial de **Servicio Renault Lutecia**, taller mecánico automotriz especializado en vehículos Renault con más de 15 años de experiencia en Ecatepec de Morelos, Estado de México y CDMX.

## Descripción General

El sitio está diseñado con una estética editorial automotriz de alta precisión, enfocada en conversión directa mediante llamadas telefónicas y cotizaciones estructuradas por WhatsApp. Incluye modo oscuro en azul marino como tema predeterminado y soporte para modo claro en tono papel técnico, con persistencia en `localStorage`.

## Características Principales

- **Sistema de temas Claro / Oscuro:** Modo oscuro en azul marino blueprint por defecto con acentos en azul Lutecia y amarillo Renault, intercambiable a modo claro desde el header (escritorio) o el menú lateral (móvil).
- **Diseño responsivo:** Header de ancho completo en escritorio y navegación móvil optimizada con menú lateral izquierdo, `safe-area-inset` para iOS/Android y controles de tema y contacto integrados.
- **Catálogo interactivo de modelos Renault:** Directorio filtrable por categoría (SUVs y Crossovers, Hatchbacks y Sedanes, Utilitarios y Trabajo, Híbridos y Eléctricos) cubriendo 17 modelos desde 2001 hasta la línea 2026.
- **Cotización directa por WhatsApp:** Formulario de presupuesto sin compromiso y accesos directos por servicio y modelo conectados a WhatsApp (`+52 55 6349 0611`).
- **Animaciones fluidas:** Secuencias de entrada y revelados al hacer scroll implementados con GSAP y `ScrollTrigger`.
- **SEO técnico y local:** Metadatos Open Graph y Twitter Card, datos estructurados JSON-LD (`WebSite`, `AutoRepair`, `FAQPage`), `robots.txt`, `sitemap.xml`, `site.webmanifest` y juego completo de favicons.

## Stack Tecnológico

- **Framework:** Vue 3 (`<script setup>`)
- **Empaquetador:** Vite 7
- **Estilos:** Tailwind CSS v4 (`@tailwindcss/postcss`)
- **Animaciones:** GSAP + ScrollTrigger
- **Iconografía:** Heroicons (`@heroicons/vue`)
- **Tipografía:** Bricolage Grotesque, IBM Plex Sans e IBM Plex Mono

## Estructura del Proyecto

```text
lutecia/
├── public/                 # Favicons, og-image, robots.txt, sitemap.xml, .htaccess
├── src/
│   ├── assets/
│   │   └── main.css        # Variables de tema, cuadrículas blueprint y Tailwind CSS v4
│   ├── components/
│   │   └── TechBackground.vue  # Fondo técnico blueprint y marca de agua geométrica
│   ├── App.vue             # Aplicación principal, secciones, catálogo, FAQ y formulario
│   └── main.js             # Punto de entrada de Vue
├── index.html              # Metadatos SEO, JSON-LD, fuentes e inicialización de tema
├── package.json
└── vite.config.js
```

## Requisitos Previos

- Node.js `^20.19.0` o `>=22.12.0`
- `pnpm`

## Instalación y Desarrollo Local

```bash
# Instalar dependencias
pnpm install

# Iniciar servidor de desarrollo (puerto 5175)
pnpm run dev
```

## Compilación para Producción

```bash
# Generar build optimizado en dist/
pnpm run build

# Previsualizar el build de producción localmente
pnpm run preview
```

Los archivos estáticos listos para despliegue se generan en la carpeta `dist/`.

## Configuración de Contacto

Los datos de contacto y mensajería se encuentran centralizados al inicio de `src/App.vue`:

- `WHATSAPP_NUMBER`: Número internacional para enlaces `wa.me`
- `TELEFONO_TEL` / `TELEFONO_DISPLAY`: Número telefónico para enlaces `tel:` y visualización
- `DIRECCION_COMPLETA`: Dirección física del taller

## Información del Taller

- **Dirección:** Av. Carlos Hank González Mz. 176 Lt. 15, Fracc. Río de Luz, Ecatepec de Morelos, C.P. 55100, Estado de México.
- **Teléfono y WhatsApp:** (55) 6349-0611
- **Horarios:** Lunes a Viernes de 8:00 AM a 6:00 PM | Sábados de 8:00 AM a 2:00 PM

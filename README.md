# Infografía: Sectores y Tecnologías Web

Trabajo visual que compara las tecnologías web más comunes en cuatro sectores: **Educativo**, **Gubernamental**, **Comercial (e‑commerce)** y **Medios**. La organización se hace por categorías: **Servicios externos**, **Backend**, **Seguridad**, **Frontend** y **CMS/Plataformas**.

## Vista previa
> Actualiza la ruta si cambias el nombre o carpeta del archivo.
![Infografía](assets/Infografiapng)

## Objetivo
Mostrar, en una sola lámina, qué tecnologías prioriza cada sector y por qué. Útil para tareas académicas, benchmarking y selección rápida de stack.

## Sectores (resumen)
| Sector | Enfoque principal | Tecnologías destacadas |
|---|---|---|
| Educativo | LMS, accesibilidad y protección de datos | GA4, GTM, reCAPTCHA, Cloudflare, SSO (Google/Office), Moodle/Canvas/Open edX, Apache/Nginx, PHP/Python, MySQL/PostgreSQL, HTTPS/HSTS, WAF |
| Gubernamental | Seguridad, cumplimiento y continuidad | CDN/WAF (Cloudflare/Akamai), Matomo/GA4, CKAN (OpenData), Leaflet/ArcGIS, Drupal/Liferay, PHP/Java/.NET, PostgreSQL/Oracle, HSTS, CSP, SSO, 2FA, SIEM |
| Comercial (e‑commerce) | UX + seguridad + rendimiento para ventas | Pasarelas (Stripe/PayPal/Adyen), antifraude (Sift/Forter), Algolia, Node.js/PHP/Java, Redis/Kafka, K8s, PCI DSS, 3DS2, React/Next, Core Web Vitals, PWA, Shopify/WooCommerce/Magento/VTEX |
| Medios | Velocidad de entrega y escala de contenido | CDN, Google Ad Manager, Chartbeat/GA4, Taboola/Outbrain, JW/Brightcove, Varnish, Elasticsearch, Next/SSR, lazy‑loading, WordPress VIP/Drupal/Ghost/Arc XP |

## Cómo regenerar (opcional)
Si incluyes un script de generación con **Pillow (PIL)**, ejecútalo así:
```
python scripts/generar_infografia.py
```
Coloca la salida en `assets/` con el mismo nombre del archivo para que el README muestre la vista previa.

## Semáforo
La infografía incluye una banda con **UX • Seguridad • Rendimiento** por sector. Verde indica foco alto, amarillo medio y se usa para comparar rápidamente prioridades.

## Créditos
Universidad Tecnológica de Panamá (FISC) — Ingeniería Web — II‑2025  
Autor: Yamar Camarena

## Licencia
MIT. Puedes adaptar el archivo para fines académicos indicando la atribución correspondiente.

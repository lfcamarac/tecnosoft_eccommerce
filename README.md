# Tecnosoft Ecommerce — WooCommerce & Multi-Channel

[![Odoo Version](https://img.shields.io/badge/Odoo-17.0--18.0-7C4DFF)](https://www.odoo.com/)
[![License](https://img.shields.io/badge/License-Proprietary%20%2F%20LGPL--3-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production-brightgreen)](#)

Suite de módulos Odoo para integrar la tienda con **WooCommerce** y, opcionalmente, con otros canales de venta (eBay, Amazon, Magento, Shopify). Incluye sincronización bidireccional, mapping de entidades, webhooks, y un módulo propio de sync Odoo→Woo por cron.

> El repositorio agrupa cuatro módulos:
> - `odoo_multi_channel_sale` — núcleo multi-canal.
> - `woocommerce_odoo_connector` — implementación WooCommerce sobre el núcleo.
> - `woo_sync` — sincronización Odoo → Woo (push de productos, stock y precios).
> - `wk_wizard_messages` — utilidad para mostrar mensajes pop-up.

---

## ¿Qué resuelve?

Centraliza en Odoo la operación de múltiples canales de e-commerce. Define un *canal* (tienda) por marketplace, mapea productos, categorías, clientes, pedidos, atributos e impuestos entre Odoo y el canal externo, y mantiene ambos sistemas en sincronía casi en tiempo real mediante crons y webhooks.

Adicionalmente, `woo_sync` proporciona un cron *Odoo → Woo* optimizado para el caso venezolano (sincronización masiva, rate-limiting, timeouts) sin tener que depender del motor genérico.

## Características

### `odoo_multi_channel_sale` (núcleo)

- Modelo `multi.channel.sale` que representa cada tienda externa (WooCommerce, eBay, etc.).
- Configuración independiente de cada canal (URL, credenciales API, zona horaria, debug).
- **Mapeo de entidades**: producto plantilla, variante, categoría, partner, orden, línea de orden, atributo, valor de atributo, lista de precios, envío, cuenta contable, diario.
- **Feeds**: `product.feed`, `order.feed`, `partner.feed`, `category.feed`, `shipping.feed`, `variant.feed` — colas de mapeo en borrador.
- Operaciones de import/export/update por modelo con botones explícitos.
- Webhooks entrantes (`multi.channel.webhook`) por canal.
- Operaciones de cron por canal (import orders/products/partners/categories).
- Soporte multi-empresa (`_check_company_auto = True`).

### `woocommerce_odoo_connector`

- Implementa WooCommerce sobre el núcleo: autenticación REST con Consumer Key/Secret.
- Wizards:
  - **Importación**: productos, pedidos, partners, categorías, operación combinada.
  - **Exportación**: productos (actualización), categorías.
- Manejo de stock al confirmar albaranes y al publicar facturas (hooks en `stock.picking` y `account.move`).
- Cancelación de pedidos sincronizada.
- Demo: `data/demo.xml` con una canal WooCommerce de ejemplo.

### `woo_sync`

- Modelo `woo.sync.instance` (URL + credenciales WooCommerce, estado `draft`/`connected`/`error`).
- Modelo `woo.sync.mapping` (mapeo de productos Odoo ↔ WooCommerce).
- Modelo `woo.sync.log` (log de operaciones).
- Cron jobs (`data/cron.xml`) — entry points en `woo.sync.cron` (`AbstractModel`):
  - `_cron_full_sync`: sincronización completa.
  - `_cron_stock_price_sync`: stock y precios.
  - `_cron_pull_images`: descarga de imágenes en background con `BATCH_SIZE = 50`.
- Procesamiento por chunks (`CHUNK_SIZE = 500`) y límite de tiempo (`MAX_CRON_SECONDS = 50 * 60`) para no agotar el worker de Odoo.
- Campos adicionales en `product.template`: `woo_pending_image_pull`, mapeo de estado.

### `wk_wizard_messages`

- Modelo transitorio `wk.wizard.message` con campo `text` (HTML).
- Método de ayuda `genrated_message(message, name)` que crea el wizard y devuelve la acción `ir.actions.act_window` lista para invocarse desde cualquier botón.

## Arquitectura

```
tecnosoft_eccommerce/
├── odoo_multi_channel_sale/                 # Núcleo
│   ├── __manifest__.py
│   ├── models/
│   │   ├── base/
│   │   │   ├── multi_channel_sale.py        # 822 líneas — canal
│   │   │   ├── multi_channel_skeleton.py    # mixin
│   │   │   ├── multi_channel_webhook.py     # webhook genérico
│   │   │   ├── sync_feeds.py                # 118 — sincronización de feeds
│   │   │   ├── ship_order.py                # confirmación de envío
│   │   │   └── message_operations.py
│   │   ├── core/                            # Herencias a modelos Odoo
│   │   ├── feeds/                           # product/order/partner/category/shipping/variant feed
│   │   └── mappings/                        # 13 modelos de mapeo
│   ├── views/                               # vistas por modelo + feeds + mappings
│   ├── wizard/imports/  exports/
│   ├── tests/
│   └── security/
│
├── woocommerce_odoo_connector/               # Implementación WooCommerce
│   ├── __manifest__.py
│   ├── models/woc_config.py                 # extensión de multi.channel.sale
│   ├── wizard/                              # import_*, export_*
│   ├── views/woc_config_views.xml
│   └── data/demo.xml
│
├── woo_sync/                                # Sync Odoo → Woo
│   ├── __manifest__.py (v18.0.1.0.0)
│   ├── models/
│   │   ├── woo_sync_instance.py             # 270 — credenciales + estado
│   │   ├── woo_sync_mapping.py              # mapeo Odoo ↔ Woo
│   │   ├── woo_sync_log.py                  # log
│   │   ├── product_template.py              # hereda product.template
│   │   └── woo_sync_cron.py                 # 1341 — lógica de cron (¡principal!)
│   ├── views/, security/, data/cron.xml
│
└── wk_wizard_messages/                      # Utilidad
    ├── __manifest__.py (v1.0.0)
    └── wizard/wizard_message.{py,xml}
```

### Modelos principales (núcleo)

| Modelo                          | Propósito                                                    |
|---------------------------------|--------------------------------------------------------------|
| `multi.channel.sale`            | Una tienda externa (WooCommerce, eBay, etc.).                |
| `multi.channel.skeleton`        | Mixin común a los modelos mapeados.                          |
| `channel.mapping.*` (×13)       | Mapeos: producto, variante, categoría, partner, orden, etc. |
| `*.feed` (×7)                   | Cola de borrador antes de commit a Odoo.                     |
| `multi.channel.webhook`         | Registro de webhooks entrantes.                              |

### Modelos propios (`woo_sync`)

| Modelo                | Propósito                                                       |
|-----------------------|-----------------------------------------------------------------|
| `woo.sync.instance`   | Configuración de la conexión (URL + credenciales WooCommerce).  |
| `woo.sync.mapping`    | Mapeo entre `product.template` y producto WooCommerce.          |
| `woo.sync.log`        | Bitácora de cada operación (estado, mensaje, timestamp).        |
| `woo.sync.cron`       | `AbstractModel` con la lógica de los crons.                     |

### Dependencias entre módulos

```
wk_wizard_messages ──┐
                     ├──> odoo_multi_channel_sale ──> woocommerce_odoo_connector
                     │
woo_sync  (independiente — funciona solo con product/stock/sale)
```

| Módulo                          | Versión | Depende de                                                | Licencia             |
|---------------------------------|---------|-----------------------------------------------------------|----------------------|
| `wk_wizard_messages`            | 1.0.0   | (base)                                                    | Other proprietary    |
| `odoo_multi_channel_sale`       | 2.8.19  | `stock_delivery`, `wk_wizard_messages`                    | Other proprietary    |
| `woocommerce_odoo_connector`    | 2.4.0   | `odoo_multi_channel_sale`                                 | Other proprietary    |
| `woo_sync`                      | 18.0.1.0.0 | `product`, `stock`, `sale`                              | LGPL-3               |

## Instalación

### Dependencias Python

```bash
pip install requests pytz python-dateutil
```

### Pasos

1. Copiar los cuatro módulos dentro de la carpeta `addons/` de Odoo.
2. Reiniciar el servidor.
3. Activar modo desarrollador y actualizar la lista de aplicaciones.
4. Instalar en este orden:
   1. `wk_wizard_messages` (utilidad común).
   2. `odoo_multi_channel_sale` (núcleo multi-canal).
   3. `woocommerce_odoo_connector` (conector WooCommerce).
   4. `woo_sync` (sincronización Odoo→Woo).
5. Tras instalar `odoo_multi_channel_sale`, configurar el menú **Multi Channel Sale → Channels**.

## Uso

### Crear un canal WooCommerce

1. **Multi Channel Sale → Channels → Create**.
2. `Channel Type = WooCommerce`, completar:
   - WooCommerce URL (`https://mitienda.com`).
   - WooCommerce Consumer Key / Secret (con permisos lectura+escritura).
   - Stock management (`qoh` / `free_qty` / `fq`).
3. *Test Connection* y, si todo es OK, *Connect*.

### Importar / exportar desde el conector WooCommerce

- **Import Operations** (wizard) — selecciona `Products`/`Orders`/`Partners`/`Categories` y ejecuta.
- Los registros llegan a los modelos `*.feed` en borrador. Confirmar uno a uno o en lote desde la vista tree.
- **Export Product** (wizard) — empuja desde Odoo hacia WooCommerce.

### Configurar `woo_sync` (push Odoo → Woo)

1. **WooSync → Instancias → Crear**.
2. Capturar URL, Consumer Key/Secret y *Probar conexión*.
3. Configurar lista de precios, fuente de stock, mapeo de impuestos.
4. Activar y dejar que los crons hagan el resto. Para forzar manualmente, llamar `sync_specific_product(instance, product_tmpl)`.

### Crons activos

| Cron                                       | Función                                                         |
|--------------------------------------------|-----------------------------------------------------------------|
| `WooSync: cron full sync`                  | Sincronización completa (productos, stock, precios).            |
| `WooSync: cron stock price sync`           | Solo stock y precios (rápido, alta frecuencia).                 |
| `WooSync: cron pull images`                | Descarga de imágenes en background con `BATCH_SIZE = 50`.       |
| `Multi Channel: import_*`                  | Importación por canal (orders, products, partners, categories). |

## Tests

`odoo_multi_channel_sale/tests/` contiene la suite del núcleo. Ejecutar con:

```bash
odoo-bin -d test_db -i odoo_multi_channel_sale --test-tags=/multi_channel_sale --stop-after-init
```

`woo_sync` no incluye tests automatizados; la validación se hace contra una tienda WooCommerce de demo: <https://multichannel.odoo-apps-demo.webkul.in/multi-channel?channel=woocommerce>.

## Glosario

- **Channel (canal)**: tienda externa configurada en `multi.channel.sale`.
- **Feed**: registro en borrador que representa una entidad externa antes de mapearse a Odoo.
- **Mapping**: asociación 1-a-1 entre un registro de Odoo y su equivalente en el canal externo.
- **Webhook**: notificación HTTP que el canal externo envía a Odoo para cambios en tiempo real.
- **Cron / Scheduled Action**: tarea programada que ejecuta sincronizaciones o mantenimientos.

## Autor y licencia

Desarrollado por **Tecnosoft** (<https://tecnosoft.dev>) sobre la base de **Webkul Software Pvt. Ltd.** (<https://webkul.com>).

| Módulo                       | Licencia            |
|------------------------------|---------------------|
| `wk_wizard_messages`         | Other proprietary   |
| `odoo_multi_channel_sale`    | Other proprietary   |
| `woocommerce_odoo_connector` | Other proprietary   |
| `woo_sync`                   | LGPL-3              |
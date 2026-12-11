# WP FlorisBoard — Windows Phone 8.1 Metro (v2.0.0)

Tema auténtico **Windows Phone 8.1 Metro** para [FlorisBoard](https://github.com/florisboard/florisboard) (compatible con `v0.5.x` y `v0.6.x` — Snygg v2), basado originalmente en [supsm/wp-florisboard](https://github.com/supsm/wp-florisboard) y reconstruido por completo para corregir legibilidad, portapapeles, Smartbar, chips de texto copiado, autocompletado y todos los paneles modernos de FlorisBoard.

## Qué se corrigió en v2.0.0
- **Portapapeles completo (27 reglas `clipboard-*`)**: encabezado, tarjetas de elementos fijados y recientes, subelementos, botones de acción rápida, menú emergente de acciones (`clipboard-item-actions-popup*`), vista previa de imágenes, indicadores de historial vacío/desactivado y diálogo de *Borrar todo*, todo con alto contraste y geometría cuadrada Metro sin bordes redondeados.
- **Smartbar y chip de texto copiado (`smartbar-candidate-clip*`)**: barra superior y botones rápidos visibles en claro y oscuro, texto copiado truncado limpiamente con elipsis y acción de pegado con acento claro al presionar.
- **Autocompletado inline (`inline-autofill-chip`)**: estilo Metro nítido compatible con gestores de contraseñas y bóvedas (como la Bóveda de WP Launcher) para credenciales y códigos OTP/2FA.
- **Legibilidad y contraste mejorados**:
  - `WP 8.1 Dark`: canvas `#141414`, teclas `#333333`, especiales `#474747`, texto blanco puro `#FFFFFF` y hints `#B8B8B8`.
  - `WP 8.1 Light`: canvas `#E6E6E6`, teclas `#FFFFFF`, especiales `#D4D4D4`, texto negro puro `#000000` y hints `#555555`.
  - Acento por defecto: **Cobalto Windows Phone 8.1 (`#0050EF`)**, fácilmente personalizable.
- **Paneles adicionales cubiertos**: selector de idiomas (`subtype-panel*`), emojis y categorías (`media-emoji-*`), barra de texto extraído, modo una mano (`one-handed-panel*`), modo incógnito, teclado flotante y popups de acentos/caracteres alternativos con estado enfocado en color de acento.

## Instalación rápida (recomendado)
1. Instala [FlorisBoard](https://github.com/florisboard/florisboard) (`v0.5.x` o `v0.6.x`).
2. Descarga el archivo **`wp-florisboard-v2.0.0.flex`** desde la sección [Releases](https://github.com/aaguirrek/wp-florisboard/releases).
3. Abre FlorisBoard y ve a **`Addons & Extensions` -> `Import`** (o abre el archivo `.flex` directamente con FlorisBoard).
4. Ve a **`Theme` -> `Day theme` / `Night theme`** y selecciona **`Windows Phone 8.1 Metro`** (`WP 8.1 Light` / `WP 8.1 Dark`).

## Instalación manual desde el repositorio
1. Clona o descarga el repositorio.
2. Comprime `extension.json` y la carpeta `stylesheets/` en la raíz de un `.zip` (renómbralo a `.flex` si prefieres).
3. En FlorisBoard ve a `Addons & Extensions -> Import` y selecciona el archivo.

## Ajustes recomendados en FlorisBoard
Algunas opciones pertenecen a FlorisBoard y complementan el estilo Windows Phone 8.1:
- `Keyboard -> Spacebar label`: **Current language**
- `Keyboard -> Layout -> Key spacing`: **2.0 dp / 2.0 dp**
- `Smartbar -> Layout`: **Suggestions & actions** (o **Actions only** según preferencia)
- `Clipboard -> Enable clipboard history`: **ON** y **Show clipboard suggestions in Smartbar**: **ON**

## Personalización del color de acento
Por defecto usa **Cobalto (`#0050EF`)** para coincidir con Windows Phone 8.1. Para cambiarlo desde FlorisBoard:
`Theme -> Manage installed themes -> Windows Phone 8.1 Metro -> Edit -> WP 8.1 Dark / WP 8.1 Light -> Edit`

Variables principales en `@defines`:
- `--accent-color`: color de acento principal (por defecto `#0050EF`)
- `--accent-color-foreground`: color de texto/icono sobre el acento (`#FFFFFF`)
- `--accent-color-glide`: estela de escritura deslizada (`rgba(0, 80, 239, 0.35)`)

## Créditos
- Tema original: [supsm/wp-florisboard](https://github.com/supsm/wp-florisboard) (licencia MIT).
- Rediseño Snygg v2 y correcciones completas v2.0.0: [aaguirrek/wp-florisboard](https://github.com/aaguirrek/wp-florisboard).

# DS Theme - Saddam Hussein (TWiLight Menu++)

🌐 **Página web / Guía online:** https://omarelcrack08.github.io/ds-theme-saddam-hussein/

Tema personalizado estilo **Nintendo DSi** para **TWiLight Menu++** (compatible con Nintendo DSi / DSi XL y Nintendo 3DS / 2DS con TWiLight Menu++).

Incluye **dos variantes** completas con fondos personalizados, interfaz, íconos y música de fondo (`bgm.pcm.raw`):

- **`sadaam husayn bial'abyad wal'aswad`** — Versión en **Blanco y Negro**
- **`sadaam husayn bial'alwan`** — Versión a **Color**

---

## Vista previa

| Blanco y Negro (`sadaam husayn bial'abyad wal'aswad`) | Color (`sadaam husayn bial'alwan`) |
| :---: | :---: |
| ![Blanco y Negro](preview/preview-bw.jpg) | ![Color](preview/preview-color.jpg) |

---

## Cómo instalar y pegar en TWiLight Menu++

### 1. Descargar el tema
- Ve a la sección [**Releases**](../../releases) y descarga el archivo `.zip`, **o** haz clic en el botón verde **Code -> Download ZIP** en la parte superior del repositorio.
- Descomprime el archivo en tu computadora.

### 2. Preparar la tarjeta SD
1. Apaga tu consola (Nintendo DSi o 3DS/2DS).
2. Saca la tarjeta SD y conéctala a tu PC.

### 3. Copiar y pegar las carpetas en TWiLight Menu++
Abre la raíz de tu tarjeta SD y entra en la siguiente ruta:

```text
SD:/_nds/TWiLightMenu/dsimenu/themes/
```

*(Si no existe la carpeta `themes` dentro de `dsimenu`, créala manualmente).*

Dentro de la carpeta `themes/` de este repositorio encontrarás las dos carpetas del tema:
- `sadaam husayn bial'abyad wal'aswad`
- `sadaam husayn bial'alwan`

**Copia y pega** esas carpetas directamente dentro de `SD:/_nds/TWiLightMenu/dsimenu/themes/`.

La estructura final en tu tarjeta SD debe quedar así:

```text
SD:/
└── _nds/
    └── TWiLightMenu/
        └── dsimenu/
            └── themes/
                ├── sadaam husayn bial'abyad wal'aswad/
                │   ├── background/
                │   ├── battery/
                │   ├── grf/
                │   ├── quickmenu/
                │   ├── sound/
                │   ├── ui/
                │   ├── volume/
                │   └── theme.ini
                └── sadaam husayn bial'alwan/
                    ├── background/
                    ├── battery/
                    ├── grf/
                    ├── quickmenu/
                    ├── sound/
                    ├── ui/
                    ├── volume/
                    └── theme.ini
```

> **Importante:** Asegúrate de pegar la carpeta de cada tema (la que contiene `theme.ini` y las subcarpetas `background`, `sound`, etc.) directamente dentro de `themes/`. No pegues los archivos sueltos ni dejes una carpeta intermedia extra (como `themes/themes/...`), o TWiLight Menu++ no lo detectará.

### 4. Activar el tema en la consola
1. Vuelve a insertar la tarjeta SD en tu consola y abre **TWiLight Menu++**.
2. Abre los **Ajustes de TWiLight Menu++** (presiona `SELECT` y toca el ícono de configuración/engranaje en la pantalla táctil, o accede desde el menú principal).
3. Entra a **Ajustes de GUI** (*GUI Settings*):
   - En **Tema** (*Theme*), asegúrate de que esté seleccionado **Nintendo DSi**.
   - En **Skin / Tema DSi** (*Skin*), elige **`sadaam husayn bial'abyad wal'aswad`** (Blanco y Negro) o **`sadaam husayn bial'alwan`** (Color).
   - *(Opcional)* Para escuchar la música incluida en el tema, cambia la opción **Música** (*Music*) a **Música del tema** (*Theme's music*).
4. Sal de los ajustes (`B`) para guardar y cargar el tema.

---

## Contenido técnico
- **Tipo de tema:** Nintendo DSi Menu (`dsimenu`)
- **Música de fondo:** Incluida en `sound/bgm.pcm.raw`
- **Paleta de interfaz:** Configurada con `UserPalette = 1` en `theme.ini` (toma el color de usuario de tu consola para los bordes y flechas).

# 🖥️ MCP — Conecta Cline con el Mundo Exterior

## 🎯 Objetivo

Entender qué es MCP, cómo funciona en Cline, y crear un MCP Server con Playwright para controlar un navegador real.

---

## Parte 1: ¿Qué es MCP?

MCP (Model Context Protocol) es un protocolo que permite a una IA conectarse con herramientas externas. Es como un **"USB para IAs"**: enchufas un MCP Server y la IA puede usarlo.

```
┌──────────┐     ┌──────────────┐     ┌─────────────┐
│  Cline   │◄───►│  MCP Server  │◄───►│  Navegador  │
│  (IA)    │     │  (tu código) │     │  API, DB... │
└──────────┘     └──────────────┘     └─────────────┘
```

### ¿Qué expone un MCP Server?

- **Tools** → funciones que Cline puede ejecutar (ej: `navegar`, `click`, `screenshot`)
- **Resources** → datos que Cline puede leer (ej: contenido de una página, archivos)

### ¿Para qué sirve?

| Sin MCP | Con MCP |
|---------|---------|
| Cline solo escribe código | Cline puede ejecutar código |
| Cline imagina cómo funciona algo | Cline lo prueba en tiempo real |
| Cline no ve el resultado visual | Cline puede hacer screenshots |
| Cline no sabe si el botón funciona | Cline puede hacer clic y ver qué pasa |

---

## Parte 2: MCP en Cline

Cline soporta MCP Servers que se comunican por **stdio** (entrada/salida estándar) o **HTTP**.

### Cómo se configura

Los MCP Servers se registran en la configuración de Cline:

```json
{
  "mcpServers": {
    "nombre-del-server": {
      "command": "comando",
      "args": ["arg1", "arg2"],
      "env": {}
    }
  }
}
```

En VS Code: **Settings → Cline → MCP Servers → Add Server**.

### Cómo lo usa Cline

1. Al iniciar, Cline conecta con los MCP Servers configurados
2. Pregunta al servidor: "¿qué tools tienes?"
3. Cuando tú pides algo que requiere una tool, Cline la ejecuta
4. El resultado vuelve a Cline y este lo procesa

---

## Parte 3: Playwright MCP Server

### ¿Qué es Playwright?

Playwright es una librería de Microsoft para automatizar navegadores (Chrome, Firefox, Edge, Safari). Permite:

- Navegar a URLs
- Hacer clic en elementos
- Rellenar formularios
- Hacer screenshots
- Extraer texto usando el árbol de accesibilidad
- Ejecutar JavaScript en la página

### ¿Por qué usarlo con Cline?

Cline puede **ver y manipular páginas web en tiempo real** sin necesidad de modelos de visión. Playwright MCP usa el árbol de accesibilidad del navegador, que es estructurado y preciso, no píxeles.

```
Tú: "Navega a index.html, rellena el formulario con Juan, haz clic en enviar y dime qué aparece"

Cline: Llama a Playwright MCP → navega → escribe → hace clic → lee el snapshot de accesibilidad → te responde
```

### Cómo funciona la instalación (lo que hicimos)

El proceso completo se divide en 3 pasos:

#### Paso 1: Leer la configuración existente

Antes de tocar nada, hay que leer el archivo `cline_mcp_settings.json` para no sobrescribir servidores que ya estén configurados.

**Ruta en Windows:**
```
%APPDATA%\Code\User\globalStorage\saoudrizwan.claude-dev\settings\cline_mcp_settings.json
```

#### Paso 2: Instalar los navegadores

Playwright necesita descargar los navegadores para funcionar. Aunque uses `npx`, la primera vez hay que instalar los binarios:

```bash
npx playwright install chromium
```

Esto descarga:
- **Chromium** (~184 MB) — el navegador Chrome para testing
- **FFmpeg** — para grabación de video
- **Chrome Headless Shell** (~114 MB) — versión sin interfaz gráfica
- **Winldd** — utilidad de sistema para Windows

Los navegadores se instalan en:
```
%USERPROFILE%\AppData\Local\ms-playwright\
```

#### Paso 3: Configurar el MCP Server en Cline

Se edita `cline_mcp_settings.json` para registrar el servidor. El nombre del servidor debe ser descriptivo, en este caso usamos `github.com/microsoft/playwright-mcp`.

```json
{
  "mcpServers": {
    "github.com/microsoft/playwright-mcp": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@playwright/mcp@latest"
      ],
      "disabled": false,
      "autoApprove": [],
      "timeout": 60
    }
  }
}
```

**Detalles importantes:**
- `"type": "stdio"` — se comunica por entrada/salida estándar
- `"command": "npx"` — ejecuta el paquete sin instalarlo globalmente
- `-y` — auto-confirma la descarga del paquete
- `"timeout": 60` — 60 segundos de tiempo máximo por operación
- `"disabled": false` — el servidor arranca automáticamente con Cline
- `"autoApprove": []` — pedirá confirmación para cada tool (más seguro)

> ⚠️ **Orden correcto**: primero instalar los navegadores, luego configurar el server. Si configuras el server antes de tener los navegadores, fallará al conectar.

### Verificación

Una vez configurado, Cline reconecta automáticamente los MCP Servers. Puedes verificar que funciona pidiendo algo como:

```
"Navega a https://example.com"
```

Si ves el título y contenido de la página en la respuesta, el servidor funciona.

### Tools que expone Playwright MCP (vía @playwright/mcp)

| Tool | ¿Qué hace? |
|------|------------|
| `browser_navigate` | Navega a una URL |
| `browser_click` | Hace clic en un elemento |
| `browser_type` | Escribe texto en un campo |
| `browser_select_option` | Selecciona una opción en un dropdown |
| `browser_snapshot` | Captura el árbol de accesibilidad (mejor que screenshot) |
| `browser_take_screenshot` | Captura la pantalla como imagen |
| `browser_evaluate` | Ejecuta JavaScript en la página |
| `browser_fill_form` | Rellena múltiples campos de un formulario a la vez |
| `browser_hover` | Pasa el ratón sobre un elemento |
| `browser_drag` | Arrastra y suelta elementos |
| `browser_press_key` | Pulsa una tecla |
| `browser_wait_for` | Espera a que aparezca/desaparezca texto o pase un tiempo |
| `browser_tabs` | Gestiona pestañas (abrir, cerrar, seleccionar) |
| `browser_close` | Cierra la página actual |
| `browser_resize` | Cambia el tamaño de la ventana |
| `browser_console_messages` | Obtiene mensajes de la consola |
| `browser_network_requests` | Lista peticiones de red |

> 💡 Diferencia clave: `@playwright/mcp@latest` (de Microsoft) es el oficial y más moderno. Existe también `@anthropic-ai/mcp-playwright` que es una versión anterior. Usa siempre `@playwright/mcp@latest`.

### Opciones avanzadas

Playwright MCP acepta argumentos adicionales para personalizar su comportamiento:

```
npx @playwright/mcp@latest --headless --browser firefox --viewport-size 1280x720
```

| Argumento | Descripción |
|-----------|-------------|
| `--headless` | Ejecuta sin interfaz gráfica |
| `--browser` | chrome, firefox, webkit o msedge |
| `--viewport-size` | Tamaño de ventana ej: `1280x720` |
| `--isolated` | No guarda perfil entre sesiones |
| `--port` | Puerto para servidor HTTP (no stdio) |
| `--caps=vision` | Activa tools por coordenadas (ratón) |
| `--caps=pdf` | Activa generación de PDFs |
| `--caps=network` | Activa mock de peticiones de red |
| `--caps=storage` | Activa gestión de cookies y localStorage |
| `--user-data-dir` | Ruta del perfil de navegador persistente |

Ejemplo con opciones:
```json
{
  "args": [
    "-y",
    "@playwright/mcp@latest",
    "--headless",
    "--viewport-size", "1920x1080",
    "--caps=storage,network"
  ]
}
```

### Cómo lo usa Cline internamente

1. Al iniciar, Cline lee `cline_mcp_settings.json`
2. Lanza cada MCP Server como un proceso hijo (child process)
3. Pregunta `ListTools` — "¿qué sabes hacer?"
4. El servidor responde con la lista de tools disponibles
5. Cuando pides algo, Cline ejecuta `CallTool` con los parámetros adecuados
6. El servidor ejecuta la acción y devuelve el resultado

---

## Parte 4: Proyecto Práctico

### Paso 1: Crea un proyecto de prueba

No necesitas instalar nada localmente. El MCP Server se ejecuta con `npx` directamente:

```bash
# Solo necesitas tener Node.js 18+ instalado
node --version
```

### Paso 2: Configura el MCP Server en Cline

Abre VS Code → Settings → Cline → MCP Servers y añade:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "-y",
        "@playwright/mcp@latest"
      ],
      "disabled": false,
      "autoApprove": [],
      "timeout": 60
    }
  }
}
```

### Paso 3: Abre `index.html`

Abre en tu navegador el archivo `index.html` que está en la raíz del proyecto. Es una página con:

- Un formulario (nombre, email, país, comentarios)
- Un botón "Mostrar alerta"
- Un botón "Incrementar contador"
- Un enlace a Playwright.dev

### Paso 4: Prueba comandos desde Cline

Una vez configurado, puedes hacer cosas como:

```
"Navega a index.html y dime qué título tiene"
```

```
"En index.html, rellena el formulario con nombre=Ana, email=ana@test.com,
país=México, comentarios=Hola mundo, y haz clic en Enviar"
```

```
"Haz clic en 'Incrementar contador' 3 veces y dime el resultado"
```

```
"Saca un screenshot de index.html y guárdalo como demo.png"
```

```
"Navega a https://playwright.dev y dime el título de la página"
```

Cada comando ejecuta las tools de Playwright automáticamente.

### Paso 5: Automatiza una prueba simple (opcional)

Puedes pedirle a Cline que escriba un script que automatice una prueba:

```
"Crea un script en Node.js que:
1. Abra index.html
2. Rellene el formulario
3. Haga clic en Enviar
4. Verifique que aparece el mensaje de éxito
5. Haga un screenshot
Usa Playwright directamente (sin MCP) para que el script sea autónomo"
```

Cline generará el script con Playwright API directamente, que puedes ejecutar sin Cline.

---

## Parte 5: Otros usos de MCP

Playwright es solo un ejemplo. MCP sirve para conectar Cline con cualquier cosa:

| MCP Server | ¿Qué hace? |
|------------|------------|
| **Playwright** | Controla un navegador |
| **Filesystem** | Lee y escribe archivos |
| **GitHub** | Crea issues, PRs, revisa código |
| **SQLite / PostgreSQL** | Consulta bases de datos |
| **Docker** | Gestiona contenedores |
| **Custom** | Tú creas el tuyo |

Para ver la lista oficial de MCP Servers: https://github.com/modelcontextprotocol/servers

---

## ⚡ Resumen

```
1. MCP = protocolo para conectar Cline con herramientas externas
2. Tools = funciones que Cline puede ejecutar
3. Playwright MCP = Cline controla un navegador real
4. Configuración: JSON en MCP Servers de Cline
5. Usos: tests, screenshots, scraping, automatización

Paso a paso:
1. Instalar navegadores: `npx playwright install chromium`
2. Configurar el server en Cline (en cline_mcp_settings.json o desde la UI)
3. Pedir a Cline que navegue, rellene, haga clic, etc.

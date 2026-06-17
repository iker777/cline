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

## Parte 2: Playwright MCP — Navegador real desde la IA

[Playwright MCP](https://github.com/microsoft/playwright-mcp) es un servidor oficial de Microsoft que permite a la IA controlar un navegador Chromium real.

### Lo que puede hacer

- Navegar a URLs
- Rellenar formularios, hacer clic, seleccionar opciones
- Capturar el árbol de accesibilidad (snapshot) — mejor que screenshot
- Tomar screenshots
- Ejecutar JavaScript en la página
- Manejar diálogos (alertas, confirmaciones)
- Gestionar pestañas

### Cómo se usa

Una vez instalado, los comandos aparecen como herramientas disponibles en Cline. Ejemplo de flujo:

1. **Navegar**: `browser_navigate` → abre una URL
2. **Rellenar**: `browser_type` → escribe en campos de texto
3. **Seleccionar**: `browser_select_option` → elige opciones en desplegables
4. **Hacer clic**: `browser_click` → pulsa botones o enlaces
5. **Snapshot**: `browser_snapshot` → captura el árbol de accesibilidad
6. **Screenshot**: `browser_take_screenshot` → captura de pantalla

### Modo headed vs headless

Por defecto el navegador se abre en **modo headed** (con ventana visible). Puedes ver cómo la IA navega, escribe y hace clic en tiempo real. La ventana aparece en tu escritorio, aunque puede quedar oculta tras otras ventanas.

Para modo invisible (sin ventana), añade `--headless` a los args.

### Demo en clase

1. Crea un `index.html` con un formulario (nombre, email, país, comentarios)
2. Pide a Cline que navegue a `file:///ruta/del/index.html`
3. Pídele que rellene el formulario y lo envíe
4. Verás el navegador moverse solo

---

## Parte 3: Otros MCP Servers interesantes

| MCP Server | Qué hace | Para qué usarlo en clase |
|---|---|---|
| **Playwright** | Controla un navegador real | Probar apps web, ver la IA interactuar visualmente |
| **Filesystem** | Lee, escribe y organiza archivos | La IA puede mover proyectos, crear estructuras de carpetas |
| **GitHub** | Gestiona repos, issues, PRs, commits | Conectar con el control de versiones desde el chat |
| **SQLite / PostgreSQL** | Conecta a bases de datos y ejecuta SQL | Inspeccionar tablas, hacer consultas en tiempo real |
| **Docker** | Gestiona contenedores e imágenes | Levantar entornos aislados para pruebas |
| **Fetch / Web** | Descarga y parsea contenido web | Leer documentación, APIs o RSS directamente |
| **Memory** | Almacena información persistente entre sesiones | La IA recuerda preferencias y contexto del proyecto |

Estos servidores se encuentran en directorios como [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) o en los repos oficiales de cada herramienta.

---

## Resumen

- MCP permite a la IA usar herramientas externas (navegador, archivos, bases de datos...)
- Cada MCP Server expone **tools** y **resources**
- Playwright MCP es el más visual: la IA controla un navegador real
- La configuración va en `cline_mcp_settings.json`
- Hay MCP Servers para casi cualquier necesidad: bases de datos, GitHub, Docker, archivos...
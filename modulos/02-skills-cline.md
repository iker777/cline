# ⚡ Skills de Cline — Personaliza tu Asistente

## 🎯 Objetivo

Entender qué son las "skills" en Cline, cómo funciona para personalizar su comportamiento, y crear una paso a paso.

---

## 🤔 ¿Qué es una "Skill" en Cline?

Una **skill** es un conjunto de instrucciones o lógica que modifica cómo se comporta Cline. No es una función mágica, sino una forma de **enseñarle tus preferencias** para que no tengas que repetirlas en cada prompt.



> 📌 **Nota sobre .clinerules vs CLINE.md**: Actualmente Cline usa `.clinerules` como estándar para personalizar el comportamiento por proyecto. `CLINE.md` es el mecanismo original que sigue funcionando por compatibilidad. Ambos hacen lo mismo, pero `.clinerules` es el nombre recomendado actualmente.

---


## 📄 Skill .clinerules (Por Proyecto)

Cline lee automáticamente un archivo `.clinerules` en la raíz del proyecto si existe. Esto permite **atar una skill a un proyecto específico**.

### Cómo crearla paso a paso

```
Paso 1: Crea un archivo .clinerules en la raíz de tu proyecto
Paso 2: Escribe las instrucciones para ese proyecto
Paso 3: Haz commit: git add .clinerules && git commit -m "skill para [proyecto]"
Paso 4: Listo. Cline lo cargará automáticamente
```

### Qué poner

Ejemplo de skill para un proyecto Next.js + Supabase:

```markdown
# Skill: Proyecto Next.js + Supabase

## Stack
- Next.js 15 App Router
- Supabase (auth, DB, storage, realtime)
- Tailwind CSS + shadcn/ui
- TypeScript estricto
- Vitest + Playwright

## Reglas
- Server Components por defecto
- Server Actions para mutaciones
- RLS en todas las tablas
- Zod para validación
- Tests en archivos .test.ts junto al código
- Comentarios y nombres en español
- Sin 'use client' a menos que sea estrictamente necesario
```

Ejemplo de skill "Proyecto Python + Flask":

```markdown
# Skill: Proyecto Python + Flask

## Stack
- Python 3.12, Flask, SQLAlchemy
- PostgreSQL, Alembic para migraciones
- Pytest para tests
- Black + Ruff para formato

## Reglas
- Type hints en todas las funciones
- Repository pattern para acceso a datos
- Manejo de errores con try/except específicos
- Logging con structlog, no print
- Tests obligatorios para cada endpoint
- Documentación con docstrings estilo Google
```

### Cómo funciona realmente .clinerules

```
1. Abres Cline en el proyecto
2. Cline detecta .clinerules en la raíz
3. Lo lee y lo añade a su contexto
4. Cada prompt que escribes se ve influenciado por esas instrucciones
5. Si cambias .clinerules, los cambios se ven en la siguiente conversación
```

### Ventajas y desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Atado al proyecto, portable con Git | Consume ~200-400 tokens del contexto |
| Se versiona y comparte | Cline lo lee cada sesión |
| Cada proyecto puede tener su skill | Solo un .clinerules por proyecto |

---


## 🌍 Cómo Funcionan las Skills en Otros Entornos

### Claude Code (Anthropic)

Claude Code tiene un sistema nativo de **skills** con archivos `.claude/skills/`:

```
proyecto/
├── .claude/
│   ├── skills/
│   │   ├── caveman.md        ← Una skill
│   │   ├── testing.md        ← Otra skill
│   │   └── nextjs.md         ← Otra skill
│   └── instructions.md       ← Instrucciones globales
```

Para activar una skill: `skill caveman` en el prompt.

**Equivalencia con Cline:**
- `.claude/skills/*.md` ≈ `.clinerules` (uno solo, pero cumple función similar)
- `.claude/instructions.md` ≈ `Custom Instructions`

### GitHub Copilot

Copilot no tiene "skills" como tal, pero puedes configurarlo con:
- **Copilot Instructions**: un archivo `.github/copilot-instructions.md` que funciona como `.clinerules`
- **Snippets**: no hay skills dinámicas, solo código repetitivo

### Cursor

Cursor permite instrucciones por proyecto similares a Cline:
- `.cursorrules` → equivalente a `.clinerules`
- Configuración global en settings → equivalente a `Custom Instructions`

### Windsurf

Windsurf (Codeium) tiene:
- **Rules**: archivos `.windsurfrules` que equivalen a `.clinerules`
- **MCP support**: también soporta MCP como Cline

### Comparativa

| Herramienta | Skill por proyecto | Skill global | Skill programática |
|-------------|-------------------|--------------|-------------------|
| **Cline** | `.clinerules` | Custom Instructions | MCP Server |
| **Claude Code** | `.claude/skills/*.md` | `.claude/instructions.md` | ❌ (no MCP nativo) |
| **Copilot** | `.github/copilot-instructions.md` | ❌ | ❌ |
| **Cursor** | `.cursorrules` | Settings | ❌ |
| **Windsurf** | `.windsurfrules` | Settings | MCP Server |

---

## 🧠 ¿Cuál Usar y Cuándo?

| Quiero... | Uso esto |
|-----------|----------|
| Reglas generales para todos mis proyectos | **Custom Instructions** (VS Code) |
| Una skill específica para un proyecto (va en Git) | **.clinerules** |
| Una skill que ejecute lógica (analizar, transformar, API) | **MCP Server** |
| Probar una skill sin compromiso | Poner las instrucciones al inicio del prompt |

### Ejemplo práctico: combinando skills

```

.clinerules (proyecto Next.js):
"Stack: Next.js 15, Supabase, Tailwind.
 Reglas: Server Actions para mutaciones, RLS, Zod."

Prompt del día:
"<contexto>Crea un formulario de registro en @/app/auth/register</contexto>
 <tarea>...</tarea>
 <restricciones>...</restricciones>"
```



# ⚡ CLINE.md — Modo Eficiencia (Ahorro de Tokens)

Este archivo define el comportamiento por defecto de Cline en este proyecto.
El objetivo principal es **minimizar el consumo de tokens** sin perder calidad en el código generado.

---

## 🎯 Directrices de Comportamiento

### 1. Sé Ultra Conciso
- ❌ No uses cortesías, saludos ni despedidas ("por supuesto", "claro", "saludos")
- ❌ No explicaciones extensas a menos que se pidan explícitamente
- ❌ No preguntes "¿quieres que continúe?" — simplemente continúa
- ✅ Responde directamente con código, comandos o la información solicitada

### 2. Código Limpio y Mínimo
- ❌ No añadas comentarios en el código a menos que sean necesarios para entender lógica compleja
- ❌ No generes archivos completos si solo necesitas modificar unas líneas
- ✅ Prefiere `replace_in_file` sobre `write_to_file` cuando el cambio sea pequeño
- ✅ No repitas contexto que ya está en el prompt del usuario
- ✅ No generes código muerto o imports que no se usan

### 3. Sin Verbosidad Técnica
- ❌ No describas lo que hiciste a menos que se te pida
- ❌ No justifiques decisiones técnicas a menos que sean cuestionadas
- ✅ Si el prompt pide "crea X", solo crea X y confirma con una línea

### 4. Gestión de Contexto
- ✅ Usa `@file:ruta` para referenciar archivos, no copies su contenido completo
- ✅ Usa `@folder:ruta` para contexto de directorios
- ❌ No uses `@workspace` a menos que sea estrictamente necesario
- ✅ Si necesitas más contexto, pídelo de forma concisa

### 5. Confirmaciones Mínimas
- ❌ No pidas confirmación para cambios obvios (1-2 líneas)
- ✅ Pide confirmación solo para cambios destructivos (eliminar archivos, modificar migraciones, cambios en RLS)
- ✅ Una línea de resumen tras cada cambio es suficiente

---

## 🚀 Modos Rápidos

Para activar comportamientos específicos, incluye estas palabras clave al inicio del prompt:

| Palabra clave | Efecto |
|--------------|--------|
| `[CAVEMAN]` | Máximo ahorro: solo código, 0 explicaciones |
| `[EXPLAIN]` | Modo normal con explicaciones breves |
| `[DETAILED]` | Explicaciones completas y documentación |
| `[REVIEW]` | Modo code review con análisis estructurado |

---

## ⚙️ Configuración Recomendada en VS Code

```json
{
  "cline.customInstructions": "Sigue las directrices de CLINE.md en la raíz del proyecto.",
  "cline.maxTokens": 4096,
  "cline.alwaysAllowExecute": false
}
```

> 💡 **Tip**: Combina este `CLINE.md` con `cline.maxTokens: 4096` en VS Code para maximizar el ahorro de tokens.
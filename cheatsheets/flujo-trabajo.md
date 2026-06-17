# 🚀 Flujo de Trabajo para Programar con IA

Guía rápida para usar en cualquier proyecto. Asume que usas **Git**, el asistente de IA que sea (Cline, Claude Code, Copilot), y que el programador es quien **decide y verifica**.

---

## 🔁 Ciclo Ideal por Feature

```
╔══════════════════════════════════════════════════════════╗
║                    CICLO COMPLETO                        ║
╠══════════════════════════════════════════════════════════╣
║                                                          ║
║  1️⃣ PLAN MODE 🧠 (tú + IA)                             ║
║     "Necesito [feature]. Vamos a planearla."             ║
║     → IA explora el proyecto, pregunta si falta contexto ║
║     → Tú y IA discutís el enfoque                        ║
║     → IA genera documentación en docs/                   ║
║       (arquitectura, decisiones, plan de implementación)  ║
║                                                          ║
║  2️⃣ REVISAS 📋 (tú)                                     ║
║     → Lees la documentación en docs/                     ║
║     → Apruebas, ajustas o descartas el plan               ║
║                                                          ║
║  3️⃣ PREPARA (tú)                                        ║
║     → git add . && git commit -m "checkpoint"            ║
║     → Así puedes deshacer si la IA se equivoca            ║
║                                                          ║
║  4️⃣ ACT MODE ⚡ (tú → IA, un paso a la vez)             ║
║     "Implementa el Paso 1 según docs/[feature].md"        ║
║     → IA genera código                                   ║
║     → Tú revisas                                          ║
║     → Si está mal: ajusta prompt y repite                 ║
║     → Si está bien: commit                                ║
║     → Siguiente paso                                     ║
║                                                          ║
║  5️⃣ CIERRE (tú)                                         ║
║     → Actualiza docs/ si algo cambió durante la impl.     ║
║                                                          ║
╚══════════════════════════════════════════════════════════╝
```

```
⚠️ REGLA DE ORO: NUNCA des un prompt sin tener claras
   estas 3 cosas: qué quieres, dónde va, cómo lo quieres.
```

---

## 📋 Antes de Cada Cambio (Protección)

```bash
# Opción 1: checkpoint rápido
git add . && git commit -m "checkpoint antes de [cambio]"

# Si la IA lía, ¿cómo lo arreglo?
git restore . # Para revertir los cambios en los archivos que ya había a antes del commit
git clean -fdn # Para ver qué va a borrar el siguiente comando
git clean -fd # Borrar archivos que no estaban en el commit anterior

# Opción 2: rama temporal (más segura)
git checkout -b ia/[descripcion]

   # Si funciona
   git checkout ramaBuena
   git merge ia/[descripcion]
   git branch -D ia/[descripcion]

   # Si no funciona
   git checkout ramaBuena
   git branch -D ia/[descripcion]
```

---

## 🧠 Cómo Pedirle a la IA

| Situación | Estructura del prompt |
|-----------|-----------------------|
| **Planear (Plan Mode)** | `Vamos a planear [feature]. Explora el proyecto, haz preguntas si falta contexto, y genera documentación en docs/[feature].md con: arquitectura, decisiones técnicas, plan de implementación paso a paso.` |
| **Crear algo nuevo** | `Crea [X] en [ruta] que haga [Y]. Usa [librerías/patrones].` |
| **Modificar algo** | `En [archivo], cambia [función A] para que [haga B]. No toques [C].` |
| **Debuggear** | `Error: [mensaje]. Contexto: [qué pasaba]. Archivos: [rutas]. Causa raíz?` |
| **Revisar código** | `Revisa este código. Busca: errores, seguridad, rendimiento.` |
| **Refactorizar** | `Refactoriza [archivo]. Problema: [X]. Objetivo: [Y]. Paso a paso.` |

---

## 🏗️ Ejemplo de docs/ en acción

Cuando planeas una feature, la IA te genera algo como esto en `docs/`:

```markdown
# docs/sistema-autenticacion.md

## Arquitectura
- NextAuth.js con proveedor Google + email
- Middleware protege /dashboard/* y /admin/*
- Sesión vía JWT en cookies HTTP-only

## Decisiones técnicas
- Por qué JWT y no database sessions: mejor rendimiento, sin DB lookup
- Por qué middleware y no layout: más seguro, corta en el edge

## Plan de implementación
1. Setup NextAuth con proveedores Google y email
2. Crear middleware que protege rutas
3. Crear página de login /auth/login
4. Crear componente UserMenu con sesión
5. Tests de autenticación
```

Luego en Act Mode: "Implementa el paso 1 según docs/sistema-autenticacion.md"

---

## ⚠️ Anti-patrones

| ❌ No hagas | ✅ Haz esto |
|-------------|-------------|
| Prompt vago ("Haz un login") | Contexto + Comando + Constreñimiento |
| Varias features en 1 prompt | 1 prompt por paso |
| Aceptar sin revisar | Revisar siempre el código generado |
| Olvidar hacer commit antes | Commit o rama antes de empezar |
| No saber qué quieres | Piensa antes de escribir el prompt |
| Implementar sin planificar | Plan Mode → docs/ → Act Mode |

---

## 💡 Regla de Oro

> **Tú eres el arquitecto. La IA es la que construye.**
> Tú decides qué hacer. La IA escribe el código. Tú verificas que está bien.
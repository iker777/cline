# 🚀 Flujo de Trabajo para Programar con IA

Guía rápida para usar en cualquier proyecto. Asume que usas **Git**, el asistente de IA que sea (Cline, Claude Code, Copilot), y que el programador es quien **decide y verifica**.

---

## 🔁 Ciclo Ideal por Feature

```
1️⃣ PLANIFICA (tú)
   "Necesito X. ¿Cómo lo abordo?"
   → Decide qué hacer antes de pedírselo a la IA

2️⃣ PREPARA (tú)
   → Haz commit o crea rama: git add . && git commit -m "checkpoint"
   → Así puedes deshacer si la IA se equivoca

3️⃣ PIDE (tú → IA)
   → Prompt con Contexto + Comando + Constreñimiento
   → Una sola cosa a la vez

4️⃣ REVISA (tú)
   → Mira el código generado. ¿Hace lo que pediste?
   → ¿Hay errores de seguridad? ¿Cosas que sobran?

5️⃣ REPITE O ACEPTA (tú)
   → Si no está bien: ajusta el prompt y vuelve al paso 3
   → Si está bien: haz commit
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
| **Crear algo nuevo** | `Crea [X] en [ruta] que haga [Y]. Usa [librerías/patrones].` |
| **Modificar algo** | `En [archivo], cambia [función A] para que [haga B]. No toques [C].` |
| **Debuggear** | `Error: [mensaje]. Contexto: [qué pasaba]. Archivos: [rutas]. Causa raíz?` |
| **Revisar código** | `Revisa este código. Busca: errores, seguridad, rendimiento.` |
| **Refactorizar** | `Refactoriza [archivo]. Problema: [X]. Objetivo: [Y]. Paso a paso.` |

---

## ⚠️ Anti-patrones

| ❌ No hagas | ✅ Haz esto |
|-------------|-------------|
| Prompt vago ("Haz un login") | Contexto + Comando + Constreñimiento |
| Varias features en 1 prompt | 1 prompt por paso |
| Aceptar sin revisar | Revisar siempre el código generado |
| Olvidar hacer commit antes | Commit o rama antes de empezar |
| No saber qué quieres | Piensa antes de escribir el prompt |

---

## 💡 Regla de Oro

> **Tú eres el arquitecto. La IA es la que construye.**
> Tú decides qué hacer. La IA escribe el código. Tú verificas que está bien.
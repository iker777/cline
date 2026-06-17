# 🧠 Prompt Engineering para Programar con IA

Guía rápida para escribir prompts que la IA entienda bien la primera vez.

---

## 🎯 Las 3 C's de un Buen Prompt

| 🎯 **Contexto** | 📋 **Comando** | 🚧 **Constreñimiento** |
|:---:|:---:|:---:|
| ¿Dónde trabajo? | ¿Qué quiero que haga? | ¿Cómo lo quiero? |
| Archivos, proyecto, | Paso concreto, | Librerías, patrones, |
| código existente | detallado | lo que NO debe hacer |

### Ejemplos

```
❌ MAL:  "Haz un botón de eliminar"
✅ BIEN: "En @/components/TaskCard.tsx, añade un botón 'Eliminar'
          que llame a deleteTask(taskId) y muestre confirmación
          antes de ejecutarse. Usa Tailwind CSS."

❌ MAL:  "Crea un dashboard"
✅ BIEN: "Crea un Server Component en @/app/dashboard/page.tsx
          que liste los proyectos del usuario desde Supabase.
          Formato: grid responsive, 3 columnas en desktop."
```

---

## 📋 Plantillas de Prompt

### Para crear algo nuevo
```
Crea [componente/archivo] en [ruta] que:

1. Props/input: [qué recibe]
2. Lógica: [qué hace paso a paso]
3. Render/output: [qué muestra o devuelve]

Reglas: [tecnologías, patrones, restricciones]
```

### Para modificar algo existente
```
En [archivo]:

1. Encuentra [función/código actual]
2. Cámbialo para que [nuevo comportamiento]
3. Mantén: [lo que NO debe cambiar]

IMPORTANTE: No toques nada fuera de esta sección.
```

### Para debuggear
```
Error: [mensaje exacto]
Contexto:
- [qué intentaba hacer]
- [qué esperaba que pasara]
- [qué pasó realmente]
Archivos: @[rutas relevantes]

Analiza la causa raíz y propón solución.
```

---

## ⚠️ Errores Comunes

| ❌ Error | ✅ Solución |
|----------|-------------|
| "Haz un login" | "Crea Server Action loginAction que valide email+password con Supabase Auth" |
| "Añade un botón" | "En Header.tsx añade botón de logout que llame a signOut" |
| Pedir 3 cosas a la vez | 1 prompt = 1 cosa |
| No decirle el contexto | Dile dónde están los archivos que necesita |
| No revisar lo que hizo | **Siempre** revisa el código antes de aceptar |

---

## 💡 Consejos Clave

1. **Sé específico**: "crea X en Y que haga Z" es mejor que "haz X"
2. **Divide problemas grandes**: parte en pasos pequeños
3. **Da ejemplos**: si quieres un patrón concreto, muestra uno similar
4. **Usa negativos**: "no uses `useEffect`, no toques el archivo X"
5. **Verifica siempre**: la IA puede alucinar APIs o librerías que no existen

---

> **Regla de oro**: Si la IA no hace lo que quieres, el problema es el prompt. Refínalo.
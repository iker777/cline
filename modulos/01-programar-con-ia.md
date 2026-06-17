# 📚 Programar con IA — Una Clase

## 🎯 Objetivo de la Clase

Entender cómo funciona programar con asistentes de IA, cómo sacarles el máximo partido, y cómo evitar los errores más comunes. En **una sola sesión**.

---

## Parte 1: La Filosofía 🧠

### El Rol que Cambia

Cuando programas con IA, tu rol cambia:

```
┌──────────────────────────────────────────────────┐
│                                                  │
│   TÚ (Arquitecto)          IA (Constructor)      │
│   ═══════════════          ════════════════       │
│                                                  │
│   • Decides qué hacer      • Escribe el código   │
│   • Diseñas la solución    • Sigue instrucciones │
│   • Das contexto           • Genera archivos     │
│   • Verificas el resultado • Ejecuta comandos    │
│   • Tomas decisiones       • Repite patrones     │
│                                                  │
└──────────────────────────────────────────────────┘
```

**La IA no decide. La IA ejecuta.** Tú sigues siendo el programador. La diferencia es que ahora escribes menos código y diriges más.

### ¿Qué NO Puede Hacer la IA?

| La IA NO puede... | Por eso TÚ debes... |
|-------------------|---------------------|
| Saber lo que tienes en mente | Explicárselo claro |
| Entender la arquitectura de tu proyecto | Dársela como contexto |
| Saber qué librerías usas | Decírselo en el prompt |
| Distinguir entre código correcto y código que "parece correcto" | Revisar lo que genera |
| Decidir por ti | Tomar las decisiones |

### ¿Qué SÍ Puede Hacer la IA?

- Escribir código rápido (muy rápido)
- Seguir patrones que le indiques
- Generar tests, documentación, tipos
- Refactorizar código existente
- Encontrar errores y proponer soluciones
- Crear componentes, APIs, migraciones, etc.

---

## Parte 2: Cómo Funciona una IA de Código ⚙️

### El Context Window

Es la memoria a corto plazo de la IA. Todo lo que la IA "ve" para responder:

```
Tu prompt ──► [ Context Window ] ──► Respuesta de la IA
                      │
                      ▼
              Capacidad limitada
           (~100K-200K tokens ≈ 300-600 páginas)
```

**Problema:** Cuando el contexto se llena, la IA empieza a olvidar cosas del principio. Esto se llama **"perder el hilo"**.

**Solución:** Dale solo la información necesaria. No le pases archivos completos si solo necesitas una función.

### Tokens

Un token es la unidad mínima que la IA procesa (aproximadamente ¾ de una palabra).

```
"Hola mundo" = 2 tokens
"const x = 5;" ≈ 4 tokens
Este párrafo ≈ 30-40 tokens
```

**Cada prompt que escribes Y cada respuesta que recibes consume tokens del context window.**

### Cómo "Piensa" la IA

La IA no piensa como un humano. La IA:

1. **Predice la siguiente palabra** basada en el contexto que le diste
2. **No sabe lo que no le dices**: si no le mencionas una librería, usará la que ella "cree" que deberías usar
3. **Alucina**: cuando no sabe algo, se lo inventa con total seguridad (APIs que no existen, funciones inventadas, etc.)
4. **Sigue patrones**: si le das un ejemplo, replicará el estilo

> ⚠️ **Alucinación**: La IA puede inventar APIs, funciones o librerías que no existen. Por eso siempre hay que verificar.

---

## Parte 3: Cómo Optimizar el Proceso 🚀

### Las 3 C's del Prompt Perfecto

```
┌─────────────────────────────────────────────────────┐
│  🎯 CONTEXTO    📋 COMANDO     🚧 CONSTREÑIMIENTO  │
│  ¿Dónde estoy?   ¿Qué quiero?   ¿Cómo lo quiero?    │
└─────────────────────────────────────────────────────┘
```

#### Contexto 🎯
Dile dónde tiene que trabajar:
- `@file:ruta` → archivo específico
- `@folder:ruta` → directorio
- Descripción manual: "tenemos un cliente de base de datos en @/lib/db.ts que..."

#### Comando 📋
Dile exactamente qué quieres:
- ❌ "Haz un login" → ✅ "Crea una función loginAction que valide email+contraseña y devuelva un token"
- ❌ "Añade un botón" → ✅ "En TaskCard.tsx añade un botón 'Eliminar' que muestre confirmación"

#### Constreñimiento 🚧
Dile cómo lo quieres:
- Librerías: "Usa Zod para validación"
- Patrones: "Server Component, no 'use client'"
- Lo que NO debe hacer: "No toques el archivo middleware.ts"

### Divide y Vencerás

```
❌ MAL: "Crea un sistema completo de comentarios con tabla SQL,
        API, componente UI, tests, y notificaciones"

✅ BIEN:
  Paso 1: "Crea la tabla comment en SQL"
  Paso 2: "Crea la API para crear comentarios"
  Paso 3: "Crea el componente CommentSection"
  Paso 4: "Añade tests"
```

**Un prompt = una cosa.** Si pides varias, la IA se saltará detalles o hará mal algunas.

### Verifica Siempre

Nunca aceptes código sin revisar. Errores comunes que la IA puede generar:

- Importar librerías que no existen
- Usar APIs deprecadas o inventadas
- Olvidar manejo de errores
- No verificar autenticación
- Generar código inseguro

```
Pregúntate siempre:
1. ¿Esto hace lo que pedí?
2. ¿Usa APIs que realmente existen?
3. ¿Maneja los casos borde (error, vacío, carga)?
4. ¿Es seguro?
```

### Gestión del Contexto

Para no saturar a la IA:

1. **Describe en vez de pegar**: "Tengo un middleware que protege /dashboard y redirige a /login si no hay sesión" en vez de pegar 200 líneas de código
2. **Haz checkpoints**: "Esto es lo que hemos hecho hasta ahora: [resumen]" cada varios pasos
3. **Empieza conversaciones nuevas**: si la tarea es muy larga, mejor empezar de cero con el contexto fresco

---

## 🌟 Técnicas Avanzadas de Prompting

### Formato XML

Estructurar el prompt con etiquetas XML mejora la precisión porque la IA distingue claramente cada sección:

```xml
<contexto>
  Proyecto web con autenticación por email. Base de datos PostgreSQL.
</contexto>

<tarea>
  Crea una función loginAction que valide email+contraseña.
</tarea>

<restricciones>
  - TypeScript estricto
  - Sin console.log
</restricciones>
```

**Por qué funciona**: las etiquetas XML actúan como separadores semánticos. La IA no confunde "esto es contexto" con "esto es lo que quiero".

**Otras etiquetas útiles**: `<ejemplo>`, `<formato>`, `<no-hagas>`, `<pasos>`, `<input>`, `<output>`.

### Dar Ejemplos (Few-Shot)

La IA **replica el estilo** de lo que le muestras. Si le das un ejemplo, seguirá ese patrón:

```
❌ Sin ejemplo: La IA usa su estilo por defecto
✅ Con ejemplo: "Así están hechos los componentes del proyecto:
   [código de ejemplo]. Ahora crea este otro igual."
```

**Útil para**: mantener consistencia, código repetitivo (CRUD, tests), guiar formato de respuesta.

### Pedir Análisis Crítico

La IA tiende a estar de acuerdo contigo. Para obtener respuestas más robustas, pídele explícitamente **que se contradiga**:

```
"Antes de darme la solución final:
1. ¿Qué suposiciones estoy haciendo que podrían ser falsas?
2. ¿Qué casos borde no estoy cubriendo?
3. ¿Qué podría salir mal en producción?
4. ¿Hay una forma más simple?

Ahora dame la solución definitiva."
```

Esto fuerza a la IA a buscar fallos en su propio razonamiento antes de responder.

---

## 🌟 Técnica: Planificar con Documentación en docs/

Antes de escribir una sola línea de código, usa el **Plan Mode** para que la IA genere documentación de diseño en una carpeta `docs/`.

### El flujo

```
En Plan Mode:
"Vamos a planear el sistema de autenticación.

Explora el proyecto, haz preguntas si necesitas más contexto,
y genera documentación en docs/sistema-autenticacion.md con:

1. Arquitectura propuesta
2. Decisiones técnicas (y por qué)
3. Plan de implementación paso a paso
4. Posibles riesgos o problemas"
```

### Lo que genera la IA en docs/

```markdown
# docs/sistema-autenticacion.md

## Arquitectura
- NextAuth.js con proveedor Google + email/password
- Middleware en edge que protege /dashboard/* y /admin/*
- Sesión vía JWT en cookies HTTP-only (no database sessions)

## Decisiones técnicas
- JWT vs Database Sessions → JWT: más rápido, sin DB lookup en cada request
- Middleware vs Layout → Middleware: corta en el edge antes de cargar la página
- Por qué NextAuth.js → ya lo usamos en el proyecto, consistencia

## Plan de implementación
  Paso 1: Configurar NextAuth con proveedores Google y email
  Paso 2: Crear middleware que protege rutas privadas
  Paso 3: Crear página /auth/login con formulario
  Paso 4: Crear componente UserMenu con información de sesión
  Paso 5: Añadir tests de autenticación (login, logout, protección de rutas)

## Riesgos
- Las sesiones JWT no se pueden invalidar en servidor (si alguien roba un token)
  → Mitigación: tokens de corta duración + refresh tokens
```

### Por qué funciona

1. **Plan Mode es barato**: explorar y documentar consume pocos tokens
2. **Tú mantienes el control**: revisas el plan antes de que se escriba código
3. **La IA programa con contexto**: cuando pasas a Act Mode, la IA ya sabe exactamente qué hacer
4. **Documentación viva**: `docs/` queda como referencia para ti y para futuras sesiones con la IA

### Cuándo usarlo

| Situación | ¿Planificar en docs/? |
|-----------|----------------------|
| Feature pequeña (1-2 archivos) | ❌ No hace falta |
| Feature mediana (3-5 archivos) | ✅ Recomendado |
| Feature grande (6+ archivos) | ✅ Obligatorio |
| Refactor importante | ✅ Obligatorio |
| Cambio de arquitectura | ✅ Obligatorio |
| Bug simple | ❌ No hace falta |

---

## Parte 4: Cómo Empezar un Proyecto Desde 0 🏗️

Este es el flujo para arrancar cualquier proyecto con IA.

### Paso 1: Tú decides la arquitectura

Antes de abrir la IA, ten claro:

```
- ¿Qué tecnologías usas? (Next.js, React, Express, Python...)
- ¿Qué base de datos? (Supabase, PostgreSQL, MongoDB...)
- ¿Qué estructura de carpetas?
- ¿Qué patrones vas a seguir?
```

La IA no decide la arquitectura. Tú se la dices y ella la implementa.

### Paso 2: Setup inicial con IA

```
Prompt:
"Inicializa un proyecto [tecnología] con [librerías].
Estructura de carpetas:
- [carpeta 1] para [propósito]
- [carpeta 2] para [propósito]
- [carpeta 3] para [propósito]
Configura: [herramientas, linters, etc.]"
```

### Paso 3: Feature a feature

```
Por cada funcionalidad:

1. TÚ: "Necesito la feature X. Va en la carpeta Y. Usa el patrón Z."
2. IA: Genera el código
3. TÚ: Revisas, pruebas, y si está bien → commit
4. Siguiente feature
```

### Paso 4: Refactor y pulido

Cuando el proyecto funciona, usa la IA para:
- Refactorizar código duplicado
- Añadir tests
- Mejorar rendimiento
- Añadir documentación

---

## 🏋️ Ejercicios Prácticos

### Ejercicio 1: Traduce requisitos a prompt

**Escenario**: Tienes un proyecto web y necesitas un formulario de registro.

**Tu tarea**: Escribe el prompt perfecto para la IA.

Incluye:
- Dónde va el archivo
- Qué campos tiene el formulario
- Qué pasa al enviarlo
- Qué tecnologías usas
- Cómo quieres que valide

```
Escribe tu prompt aquí:
_________________________________________________
_________________________________________________
_________________________________________________
_________________________________________________
```

### Ejercicio 2: Identifica el error en el prompt

```
Prompt: "Crea un dashboard con los datos del usuario"
```

¿Qué le falta a este prompt? Escríbelo:

```
Falta: _________________________________________
       _________________________________________
       _________________________________________
```

### Ejercicio 3: El ciclo completo

Imagina que empiezas un proyecto desde cero. Escribe los pasos (1 prompt por paso) que le darías a la IA para:

1. Inicializar el proyecto
2. Crear la base de datos
3. Crear la página principal
4. Añadir autenticación
5. Añadir una funcionalidad concreta (la que quieras)

```
Paso 1: _________________________________________
_________________________________________________

Paso 2: _________________________________________
_________________________________________________

Paso 3: _________________________________________
_________________________________________________

Paso 4: _________________________________________
_________________________________________________

Paso 5: _________________________________________
_________________________________________________
```

---

## 📋 Checklist para tu Próximo Proyecto

- [ ] Antes de abrir la IA: tengo clara la arquitectura
- [ ] Cada prompt tiene Contexto + Comando + Constreñimiento
- [ ] Hago commit antes de cada cambio grande
- [ ] Pido una cosa a la vez
- [ ] Reviso el código que genera la IA
- [ ] Si algo no funciona, refino el prompt (no culpo a la IA)
- [ ] No dejo que la IA decida por mí

---

## 💡 Resumen para Llevarte a Casa

```
1. TÚ eres el programador. La IA es una herramienta.
2. Prompt = Contexto + Comando + Constreñimiento
3. Una cosa a la vez.
4. Verifica siempre.
5. Si la IA se equivoca, el prompt no fue claro.
```

> **La IA no te va a quitar el trabajo. El programador que sabe usar IA, sí.**
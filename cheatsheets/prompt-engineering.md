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

## 📐 Formato XML para Prompts

Una técnica avanzada que mejora la precisión de la IA es estructurar el prompt con etiquetas XML. Las etiquetas actúan como **separadores semánticos** que la IA entiende perfectamente.

### Ejemplo

```xml
<contexto>
  Proyecto web con autenticación por email. Base de datos PostgreSQL con Supabase.
</contexto>

<tarea>
  Crea una función loginAction que valide email+contraseña y devuelva el usuario.
</tarea>

<restricciones>
  - TypeScript estricto
  - Sin console.log en producción
</restricciones>

<ejemplo>
  Así hacemos acciones similares en el proyecto:
  ```typescript
  export async function createUser(data: FormData) {
    const user = await getUser();
    if (!user) throw new Error("No autenticado");
    // ...
  }
  ```
</ejemplo>
```

### Etiquetas útiles

| Etiqueta | Para qué sirve |
|----------|----------------|
| `<contexto>` | Lo que ya existe en el proyecto |
| `<tarea>` | Lo que tiene que hacer |
| `<restricciones>` | Cómo lo tiene que hacer |
| `<ejemplo>` | El patrón que debe seguir |
| `<formato>` | Cómo quieres la respuesta (JSON, código, etc.) |
| `<input>` | Datos de entrada específicos |
| `<output>` | Estructura esperada de la respuesta |
| `<no-hagas>` | Lo que debe evitar explícitamente |
| `<pasos>` | Secuencia paso a paso |

---

## 🎯 Técnica: Dar Ejemplos (Few-Shot)

La IA aprende del contexto. Si le das un ejemplo de cómo quieres el código, replicará ese estilo exactamente.

### Sin ejemplo
```
Crea un componente de tarjeta de producto.
```
→ La IA usará su estilo por defecto (quizás no el que quieres).

### Con ejemplo
```xml
<ejemplo>
  Así están hechos los componentes en este proyecto:
  
  export function UserCard({ user }: { user: User }) {
    return (
      <div className="rounded-lg border p-4">
        <h2 className="text-lg font-bold">{user.name}</h2>
      </div>
    );
  }
</ejemplo>

<tarea>
  Crea un ProductCard siguiendo exactamente el mismo patrón.
  Props: { product: Product }
  Muestra: nombre, precio, imagen.
</tarea>
```
→ La IA replicará el patrón exacto (misma estructura, mismos estilos).

### Cuándo dar ejemplos
- Cuando tienes un **estilo/patrón establecido** en tu proyecto
- Cuando la IA insiste en usar un patrón que no te gusta
- Para código repetitivo (CRUD, tests, componentes similares)
- Para guiar el **formato de la respuesta** (JSON, markdown, etc.)

---

## 🔄 Técnica: Pedir Análisis Crítico y Contradicción

La IA está entrenada para ser complaciente. Tiende a estar de acuerdo contigo. Para obtener respuestas más robustas, pídele explícitamente que se contradiga o critique.

### Pedir que cuestione tu enfoque
```xml
<contexto>
  Quiero almacenar las contraseñas en texto plano en la base de datos.
</contexto>

<instruccion>
  Analiza mi propuesta en dos partes:
  
  1. <a-favor>Argumenta a favor de mi enfoque</a-favor>
  2. <en-contra>Critica mi enfoque, dime por qué es una mala idea
     y proponme alternativas mejores</en-contra>
</instruccion>
```

### Autocrítica forzada antes de responder
```xml
<tarea>
  Dame el diseño de la base de datos para un sistema de comentarios.
</tarea>

<revisa>
  Antes de darme la solución final:
  
  1. ¿Qué suposiciones estoy haciendo que podrían ser falsas?
  2. ¿Qué casos borde no estoy cubriendo?
  3. ¿Qué podría salir mal en producción?
  4. ¿Hay una forma más simple de hacer esto?
  
  Ahora dame la solución definitiva incorporando las mejoras.
</revisa>
```

### Comparar enfoques
```xml
Para implementar autenticación, necesito decidir entre:

<opcion-a>
  JWT tradicional, almacenado en localStorage.
</opcion-a>

<opcion-b>
  Cookies HTTP-only con refresh tokens.
</opcion-b>

<analisis>
  - Ventajas e inconvenientes de cada una
  - Cuál elegirías para un proyecto pequeño vs grande
  - Recomendación final con justificación
</analisis>
```

### Por qué funciona
- La IA está entrenada para ser **servicial y complaciente**
- Si no le pides crítica, asumirá que tu enfoque es correcto
- Al pedirle explícitamente **"critica esto"**, cambia de modo y busca fallos
- Obtienes una respuesta más equilibrada y útil

---

## 💡 Consejos Clave

1. **Sé específico**: "crea X en Y que haga Z" es mejor que "haz X"
2. **Divide problemas grandes**: parte en pasos pequeños
3. **Da ejemplos**: si quieres un patrón concreto, muestra uno similar
4. **Usa negativos**: "no uses `useEffect`, no toques el archivo X"
5. **Usa XML**: estructura tu prompt con etiquetas para mayor claridad
6. **Pide crítica**: fuerza a la IA a cuestionar su propia solución
7. **Verifica siempre**: la IA puede alucinar APIs o librerías que no existen

---

> **Regla de oro**: Si la IA no hace lo que quieres, el problema es el prompt. Refínalo.
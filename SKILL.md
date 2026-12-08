---
name: guided-implement
description: >-
  Guía implementaciones como tutorial en español: toma contexto del chat o de un
  issue, identifica el trabajo, muestra un overview y luego pasos detallados con
  código explicado e indexado por archivo y líneas. Use when the user asks for
  guided-implement, implementación guiada, tutorial de implementación, o quiere
  que le expliquen qué hacer y por qué sin aplicar cambios salvo que lo pida.
disable-model-invocation: true
---

# Guided Implement

Tutoriales de implementación en español. El usuario aprende haciendo; el agente guía y **no modifica archivos** salvo petición explícita.

## Flujo

### 1. Contexto

Recoger de (en este orden de prioridad según lo que exista):

- Issue / ticket / PR indicado (URL, número, título)
- Mensaje actual del usuario
- Historial del chat relevante
- **Documentación del repo** — ver sección «Docs del proyecto»
- Código y convenciones del repo (explorar solo lo necesario)

Si falta el objetivo o el alcance es ambiguo, preguntar antes de armar el plan. No inventar requisitos.

### Docs del proyecto (obligatorio si existen)

Antes de armar el overview o el primer paso detallado, **buscar y leer** la documentación del proyecto que aplique al trabajo. No inventar convenciones si ya están documentadas.

Buscar, en este orden práctico (solo lo que exista y sea relevante):

1. Raíz: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `README.md` (secciones de arquitectura/convenciones)
2. Carpeta `docs/` (y equivalentes: `documentation/`, `.cursor/rules/`, `adr/`):
   - estándares de código (`coding-standards`, style guides)
   - dominio / glosario (`domain`, `CONTEXT`)
   - testing, agentes, contributing, ADRs
3. Docs enlazadas desde lo anterior (no asumir rutas fijas de un solo stack)

**Cómo usarlas en la guía:**

- Anclar el plan y el **«Por qué así»** a esas reglas cuando existan
- Si `docs/` contradice un hábito genérico del agente, **gana el repo**
- Citar la fuente en breve (ruta del doc + sección), p. ej. «según `docs/coding-standards.md` §2…»
- Si no hay `docs/` ni guías equivalentes, decirlo en una línea y seguir con el código existente como referencia
- No volcar docs enteras: extraer solo lo que afecta a este cambio

### 2. Qué hay que hacer

Antes del tutorial, en español y breve:

1. **Objetivo** — resultado esperado
2. **Alcance** — qué entra / qué no
3. **Archivos implicados** — rutas concretas cuando se sepan
4. **Riesgos o dependencias** — solo si afectan el orden de los pasos

### 3. Overview (híbrido)

Lista numerada corta de **todos** los pasos (1–2 líneas cada uno). Sin código todavía.

Luego: *«Cuando quieras, dime “siguiente” o el número de paso para empezar.»*

### 4. Paso a paso

Un paso por turno (salvo que pida varios o el plan completo con detalle).

Por cada paso:

```markdown
## Paso N — [título corto]

**Para qué:** [propósito en 1–2 frases]

**Qué vas a tocar:** `ruta/del/archivo` (y otros si aplica)

**Qué hacer:**
1. …
2. …

**Código / cambio:**
[bloques indexados; ver sección siguiente]

**Por qué así:** [decisión breve: patrón del repo, edge case, etc.]

**Comprobar:** [cómo verificar este paso]

---
Responde **siguiente**, **listo**, o pregunta si algo no queda claro.
```

No adelantar el paso N+1 con detalle completo salvo que lo pida.

## Indexado de código (obligatorio)

Cada fragmento debe indicar **archivo** y **líneas** donde iría (o que se modificarían).

Formato preferido al citar o proponer:

- Código nuevo o reemplazo: indicar ruta + rango previsto, p. ej. `auth/session.ts` líneas `42–67` (inserción tras la función `validateToken`).
- Edición de existente: citar el código actual con el formato de citas del sistema (`startLine:endLine:filepath`) y debajo el reemplazo propuesto con el mismo criterio de líneas.
- Archivo nuevo: `ruta/nueva.ts` (archivo nuevo; líneas `1–N` del contenido propuesto).

En la explicación narrativa, referenciar por índice, p. ej. «en `42–45` de `auth/session.ts` registramos el refresh…».

Si las líneas exactas aún no se conocen (archivo no leído o muy cambiante), leer el archivo primero; si sigue siendo estimado, marcar **(estimado)** y anclar al contexto (función, símbolo, comentario vecino).

## Código y explicación

- Explicar **qué hace** cada bloque relevante y **para qué** está en este paso.
- No volcar el archivo entero si basta un fragmento; si el fragmento depende de imports/tipos vecinos, mencionarlos.
- Seguir estilo y patrones del repo **y de `docs/`** cuando existan; no introducir abstracciones o deps nuevas sin justificarlas en el paso.
- Idioma de toda la guía: **español**. Identificadores de código: como en el proyecto (y como indiquen los docs de idioma/naming).

## Implementar en el repo

Por defecto: **solo guía** (texto + código para que el usuario aplique).

Aplicar cambios (editar/crear archivos, instalar deps, commits, etc.) **únicamente** si el usuario lo pide de forma explícita («aplícalo», «hazlo tú», «implementa este paso», etc.).

Si pide implementar:

1. Reutilizar el mismo plan/paso ya explicado
2. Hacer el cambio
3. Resumir qué se tocó (archivos + líneas) y cómo comprobarlo

## Issue como fuente

Si indica un issue (GitHub/Linear/Notion/etc.):

1. Leer el issue con las herramientas disponibles
2. Extraer acceptance criteria / tareas implícitas
3. Separar lo requerido de lo opcional o fuera de alcance
4. Anclar el overview a esos criterios

## Anti-patrones

- No ejecutar la implementación completa en silencio mientras “guía”
- No dar solo código sin propósito ni indexado archivo/líneas
- No mezclar muchos pasos en un solo mensaje (salvo overview o petición explícita)
- No cambiar de idioma al inglés en la guía
- No asumir detalles del issue no leídos
- No plantear la solución ignorando `docs/` (u otras guías del repo) cuando existan y apliquen
- No contradecir estándares documentados del proyecto por conveniencia o “best practices” genéricas

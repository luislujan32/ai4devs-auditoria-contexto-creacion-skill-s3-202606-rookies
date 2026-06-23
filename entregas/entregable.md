# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** Luis Lujan (@luislujan32)
- **Fecha de entrega:** 23/06/2026
- **Repo auditado en la Parte A** Proyecto laboral hecho en NodeJs con Ts, Bull Arena y Redis

---

## 1. Hallazgos de la auditoría (Parte A)

> El ejercicio lo realicé con Claude Code. El proyecto todavía no tenía documentación preparada para
> agentes ni contexto de IA. En líneas generales es un proyecto que maneja información de candidatos de distintas integraciones hacia un ATS.

### 1.El agente pudo inferir bastante bien la arquitectura técnica general

Claude identificó correctamente que el proyecto es un servicio backend en Node.js/TypeScript orientado a procesamiento asincrónico con colas. Detectó el uso de Express para endpoints HTTP, Bull sobre Redis para procesamiento de jobs, una interfaz de monitoreo de colas, integración con Pub/Sub, configuración por ambiente, Docker/Kubernetes y logging estructurado.

También pudo reconstruir una idea general de la estructura del proyecto: entrypoint, rutas HTTP, workers de colas, servicios externos, capa de orquestación, modelos/cache y tipos.

Me sorprende cómo el agente infiere la estructura y el contexto del proyecto, porque si bien la tecnología seguramente la infiere del package.json, si el código está relativamente organizado, puede avanzar con un "contexto vago" que el programador pueda darle (puede que el mismo ni siquiera conozca el proyecto).

### 2.El agente entendió el pipeline general, pero le faltó profundidad sobre el flujo real

Claude logró ver que el sistema procesa información provenientes de aplicaciones Thirdparties y que usa una cadena de colas para sincronizar, descargar y guardar información. Sin embargo, su descripción quedó más cerca de un mapa general que de una explicación precisa del flujo real.

Por ejemplo, pudo detectar que existen colas del estilo PORTAL_SYNC, PORTAL_CV_DOWNLOAD y PORTAL_CV_SAVE, pero no siempre explicó con suficiente detalle qué hace cada etapa, qué endpoint inicia realmente el flujo, qué partes están activas y qué partes parecen históricas, comentadas o en transición.

Tiene mucho sentido esto, la lógica de negocio no siempre está expresada de manera efectiva en el código (lo que el sistema está diseñado para "hacer" vs lo que efectivamente pasa en el código).

### 3.El contexto de negocio no se puede inferir solo desde el código

El principal hueco fue el “por qué” del servicio. El repositorio permite ver que hay colas, Redis, endpoints y llamadas a APIs externas, pero no explica por sí solo el problema original que motivó el sistema.

El servicio existe para optimizar la entrada de postulantes desde Portales hacia la plataforma principal. Antes, el proceso era más lento y propenso a errores, especialmente cuando había postulantes repetidos o cuando una misma persona ya existía en otra vacante y debía tratarse con una lógica especial. El sistema de colas permite procesar esos casos de forma más controlada, descargando y guardando postulantes por etapas y sobre todo, pudiendo guardar cada proceso para poder volver a ese punto anterior si fuera necesario.

Ese contexto cambia mucho la lectura del código. Sin él, el agente puede describir técnicamente el pipeline, pero no entiende qué riesgos funcionales tiene tocar una cola, modificar un endpoint o cambiar una regla de deduplicación. Y esto es exponencial cuando el proyecto actual es un microservicio de otro proyecto más grande donde está centralizada la lógica.

### 4.Redis aparece como pieza central, pero requiere una exploración específica

Claude detectó Redis y Bull, pero el análisis general no alcanzó para explicar bien cómo se usa Redis como estado del proceso. En este proyecto Redis no es solamente “cache”; también guarda tokens, progreso de sincronización, contadores, IDs de jobs, listas de completados, errores o información necesaria para continuar procesos largos.

En este caso me sorprendió que la información que recabara Claude no fuera suficiente para entender cómo se usa Redis. Ni siquiera documentó el entry point visual que es el "/arena" que permite ver el estado de las colas y el monitoreo de jobs, o que el mismo tuviera un login con basic autentication.

Aquí se debe pasar un prompt más grande, y mejor armado para una 2da exploración enfocada en Redis y el ciclo de vida de las claves.

---

## 2. SKILL.md de la skill creada (Parte B)

````markdown
---
name: change-summary
description: Use this skill when the user asks for a summary of code changes, a PR summary, a handoff note, a commit summary, or a final development task recap.
---

# Change Summary Skill

Usa esta skill para generar un resumen claro de cambios después de una tarea de desarrollo.

El objetivo es ayudar al usuario a entender qué cambió, por qué cambió, cómo se validó y qué debería tenerse en cuenta antes de commitear, abrir un PR o hacer handoff del trabajo.

## Cuándo usar esta skill

Usa esta skill cuando el usuario pida:

- un resumen de cambios;
- un cierre de tarea;
- un resumen para PR;
- una nota de handoff;
- un mensaje o resumen de commit;
- una explicación final de cambios implementados;
- un resumen del diff actual.

Ejemplos:

- "Resumime estos cambios."
- "Armame un change-summary."
- "Preparame un resumen para el PR."
- "Qué cambió en esta rama?"
- "Ayudame a escribir el resumen del commit."
- "Dejame un handoff de esta tarea."

## Idioma de salida

Responder en el mismo idioma del usuario.

Si el usuario escribe en español, generar el resumen en español.
Si el usuario escribe en inglés, generar el resumen en inglés.

## Qué inspeccionar antes de escribir

Antes de producir el resumen, revisar el contexto disponible:

1. El pedido original del usuario.
2. El plan aprobado, si existe.
3. El diff actual, si está disponible.
4. Los archivos modificados.
5. Tests, comandos o validaciones manuales realizadas.
6. Riesgos, pendientes o limitaciones mencionadas durante la conversación.

Si falta información, decirlo explícitamente.

No inventar validaciones, tests ni razones de negocio que no fueron provistas u observadas.

## Formato de salida

Usar esta estructura por defecto:

```markdown
## Resumen de cambios

### Qué cambió

- ...

### Por qué cambió

- ...

### Archivos relevantes

- `path/to/file`: explicación breve
- `path/to/other-file`: explicación breve

### Validación

- ...

### Riesgos o pendientes

- ...

### Commit sugerido

`type(scope): mensaje breve`
Reglas
Ser claro y concreto.
Separar hechos de supuestos.
Si no se corrieron tests, decir: "No se ejecutó validación automática."
Si la validación fue manual, describir exactamente qué se revisó.
No afirmar que el cambio es seguro si no hay evidencia.
No modificar archivos.
No crear commits.
No hacer stage de cambios.
No ocultar riesgos ni pendientes.
No incluir secretos, credenciales, tokens ni datos sensibles de usuarios.
Guía para commit sugerido

Cuando sugieras un commit, preferir Conventional Commits si aplica:

feat(scope): ...
fix(scope): ...
docs(scope): ...
refactor(scope): ...
test(scope): ...
chore(scope): ...

Si el scope no está claro, omitirlo antes que inventarlo.

Si el diff es grande o confuso

Si el diff es grande, ruidoso o mezcla cambios no relacionados:

Decir que el diff parece amplio o mixto.
Agrupar cambios por área.
Identificar cualquier cosa que parezca fuera del scope original.
Pedir aclaración solo si la ambigüedad impide hacer un resumen útil.

---

## 3. Diario de decisiones

_Skill creada:_ `change-summary` — una skill para generar un resumen claro de cambios después de una tarea de desarrollo, útil para PR, commit o handoff.

_Decisiones de diseño tomadas:_

- Decisión 1: decidí crear esta skill de resumen de cambios porque es algo que necesito con frecuencia al cerrar tareas en el trabajo. Muchas veces termino una implementación y necesito explicar rápidamente qué cambió, por qué, cómo lo validé y qué riesgos quedan. Sobre todo ahora, que los PRs los está validando otra IA, es mejor darle el contexto necesario para que revise de la mejor manera, y también para el observador humano, que pueda darle contexto apropiado a su propia IA de revisión.
- Decisión 2: decidí hacerlo de la manera más completa posible con mi nivel actual de conocomiento, ya que a medida que aprendo contenido en el Máster, lo voy aplicando a mi actual trabajo y a mis proyectos personales.
- Decisión 3: decidí que la skill sea genérica y no específica de un repo. La idea es poder usarla tanto en proyectos de trabajo como en proyectos personales, sin atarla a un stack concreto.
- Decisión 4: definí una salida con secciones fijas: qué cambió, por qué cambió, archivos relevantes, validación, riesgos o pendientes y commit sugerido. Me pareció útil tener siempre el mismo formato para no olvidarme de puntos importantes.
- Decisión 5: decidí que la skill no haga commits, no modifique archivos y no stagee cambios. Su responsabilidad es ayudar a resumir y dejar contexto, no ejecutar acciones sobre el repo. Eso seguramente será tarea de otra Skill cuando tenga más conocimieento.
- Decisión 6: agregué una regla explícita para no inventar validaciones. Si no se corrieron tests o no hubo validación manual, prefiero que lo diga claramente antes que generar una sensación falsa de seguridad. Esto me da una señal de alerta para saber si realmente la tarea está terminada, o qué pude haber omitido para que la skill no haga el trabajo.

## _Qué me resultó fácil:_

- Definir el propósito de la skill, porque responde a una necesidad real de mi flujo diario.
- Pensar el formato de salida, ya que es parecido a lo que normalmente necesito para cerrar una tarea o preparar un PR.
- Definir algunos límites básicos: no commitear, no modificar archivos y no inventar validaciones.

_Qué me resultó ambiguo o difícil de decidir:_

- Me costó decidir qué tan amplia debía ser la `description`. Si es muy amplia, Claude podría activarla en cualquier pedido de resumen; si es muy específica, quizás no se active cuando la necesito.
- Dudé sobre cuánto detalle poner en las instrucciones. Quería que fuera útil, pero sin convertirla en una checklist demasiado larga o pesada. - Me quedó la duda de si conviene incluir ejemplos concretos de buenos y malos resúmenes. Para esta primera versión preferí mantenerla simple.
- Lo más complejo fué armarlo de una manera que considero usable, por lo que tuve que decidir si usar IA o no para que me asista en la idea una vez expresada. Decidí usarla, ya que la Skill la voy a llevar a mi día a día, y de esta manera también aprendo cómo armarla.

_Tiempo real invertido:_

- Lectura previa sobre skills (material del Máster): unos 50 minutos.
- Diseño de la skill (sin IA): 30 minutos.
- Escritura del `SKILL.md`: 5 minutos.
  Total aproximado: casi hora y media.

## _Qué probarías si tuvieras más tiempo:_

- Probar la skill con un diff real más grande y con cambios mezclados para ver si agrupa bien la información.
- Ajustar la `description` si noto que Claude la activa demasiado o demasiado poco.
- Compararla con una futura skill de `diff-review`, para separar mejor “resumir cambios” de “evaluar si los cambios están bien”.

## _¿Usaste IA para crear la skill?_ (qué partes generaste con IA y qué partes decidiste tú)

Sí. Usé IA para ayudarme a pensar la estructura inicial de la skill, el formato del `SKILL.md` y posibles secciones de salida. Las decisiones principales las tomé yo: elegir `change-summary` como skill, mantenerla genérica, no atarla a un repo específico, limitarla a resumir sin modificar archivos y exigir que no invente validaciones. Y use la IA para que me asista en cómo armarla de manera más ópmima, si hay secciones que debía complementar, mejorar y también que pude haber omitido por falta de conocimiento. De hecho el ampliar en algún mvp el `diff-review` fué idea de la IA a partir de la skill que le planteé.

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas?
  Si, lo probé en 2 repos distintos, uno laborarl, el otro personal. Lo diseñe para ser genérico y funcionó como esperaba.
- ¿El resultado fue el que querías?
  Sin dudas, mejor de lo que esperaba o pudiera haber hecho sin ayuda de la IA
```
````

# METODOLOGIA.md — Cómo trabajar con el agente en un problema Java

Esta guía es el complemento humano de los tres archivos de configuración del agente:
- `AGENTS.md` — setup y convenciones del proyecto
- `rules/java-code-rules.md` — prohibiciones concretas de sintaxis y patrones
- `skills/java-dev-workflow.md` — flujo completo de análisis a verificación

Las reglas técnicas viven en esos archivos. Este documento te enseña a **activarlas correctamente** cuando llegás a un problema nuevo y necesitás resolverlo con el agente de forma eficiente.

**La regla de oro: vos tomás las decisiones de diseño, el agente las ejecuta.**

---

## El problema que hay que evitar

Pasarle el enunciado al agente sin análisis previo y esperar que "lo resuelva". El agente va a tomar todas las decisiones de diseño por vos y, si divergen de lo esperado, vas a iterar sin llegar a nada.

---

## Paso 1 — Análisis en papel (antes de abrir la computadora)

Con lápiz sobre el enunciado, marcá:

| Qué buscar | Para qué sirve |
|---|---|
| **Sustantivos** | Candidatos a clases/interfaces |
| **Verbos** | Candidatos a métodos |
| Palabras como "aleatorio", "consola", "externo" | Candidatos a Mock |
| "no puede repetirse", "en orden", "máximo X" | Restricciones → edge cases en tests |
| "debe lanzar error si..." | Casos de excepción a testear |

Al terminar este paso debés poder responder:
- ¿Qué clases necesito y qué hace cada una?
- ¿Qué dependencias voy a mockear?
- ¿Qué colección uso para cada dato y por qué?
- ¿Cuáles son los 3-4 casos de test más importantes?

---

## Paso 2 — Redactar el prompt

Un prompt bien redactado elimina el 80% de las iteraciones. Usá esta plantilla:

```
Ejecutá el skill java-dev-workflow.md sobre el siguiente problema.

## Enunciado
[Transcribir textualmente. No resumir ni interpretar.]

## Mi análisis previo (confirmar antes de codificar)

Entidades identificadas:
- [ClaseA]: responsabilidad [X]
- [ClaseB]: responsabilidad [Y]

Dependencias a mockear:
- [Random / Scanner / Servicio]: porque [razón]

Colecciones propuestas:
- Para [dato X]: [HashMap] porque [razón de eficiencia]
- Para [dato Y]: [ArrayList] porque [razón]

Casos de test identificados:
- Happy path: [descripción]
- Edge case vacío: [descripción]
- Edge case límite: [descripción]
- Excepción: [descripción]

## Instrucción
Ejecutá el Paso 1 del skill (análisis) con mi análisis previo como base.
Confirmá, corregí o ampliá antes de continuar al Paso 2.
```

**Por qué incluir tu propio análisis**: para que el agente lo *confirme o corrija*, no para que lo *invente*. Esa diferencia elimina la mayor fuente de iteraciones.

---

## Paso 3 — Validar el análisis del agente

El agente responde con un análisis antes del código. Revisá:

| Señal de problema | Qué pedirle |
|---|---|
| Una clase hace lógica de negocio Y maneja consola | "Separar en clase de servicio y clase de I/O" |
| Propone `new Random()` dentro de un servicio | "Inyectar Random por constructor" |
| Usa `LinkedList` para acceso por índice | "Reemplazar con ArrayList" |
| Solo menciona happy path en los tests | "Agregar edge case vacío, límite y excepción" |
| Propone dos `for` anidados para contar | "Reescribir en una pasada con HashMap → O(N)" |

Corregí lo que necesites antes de pedir el código.

---

## Paso 4 — Iterar con precisión quirúrgica

Si el código generado tiene un problema, señalá exactamente qué está mal y acotá el scope:

```
// ✅ Prompt acotado
"En MazoService.java, el método validarMano tiene dos for anidados → O(N²).
Reescribilo en una sola pasada usando HashMap. No toques ningún otro método."

// ❌ Prompt vago — puede romper lo que ya funciona
"Mejorá la eficiencia del código."
```

---

## Paso 5 — Checklist de cierre

Ítems que más frecuentemente fallan:

- [ ] `mvn test` pasa en verde
- [ ] Sin `System.out` / `Scanner` en clases de servicio
- [ ] Sin `new DependenciaExterna()` dentro de clases de servicio
- [ ] Sin dos `for` anidados sobre la misma colección
- [ ] Tests de excepción con `assertThrows`
- [ ] Cada test tiene `// Arrange`, `// Act`, `// Assert`
- [ ] Releer el enunciado: ¿el programa hace exactamente lo que pedía?

---

## Flujo completo

```
Enunciado
    │
    ▼
Análisis en papel (lápiz)
  → entidades, métodos, mocks, colecciones, edge cases
    │
    ▼
Prompt con plantilla
  → enunciado + tu análisis + instrucción de espera
    │
    ▼
Agente ejecuta Paso 1 del skill (análisis)
    │
¿Hay problemas de diseño?
Sí → prompt acotado   No ↓
    │
    ▼
Agente ejecuta Pasos 2-4 del skill (diseño + código + tests)
    │
    ▼
Checklist de cierre (Paso 5 del skill)
    │
    ▼
mvn test → verde
    │
    ▼
Releer enunciado original → entregar
```
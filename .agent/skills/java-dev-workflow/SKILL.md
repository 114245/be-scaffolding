---
name: java-dev-workflow
description: "Flujo paso a paso obligatorio para análisis, diseño, codificación y testing de problemas en Java."
---

# skills/java-dev-workflow.md — Flujo de desarrollo Java

Este skill define el workflow completo que el agente ejecuta ante **cualquier problema Java**. Los pasos son secuenciales y ninguno se salta. Cada checkpoint marcado con 🔴 requiere confirmación del usuario antes de continuar.

---

## Paso 1 — Análisis del problema 🔴

Antes de abrir un archivo `.java`, el agente responde estas preguntas y las presenta al usuario:

**Dominio**
- ¿Cuáles son las entidades? (sustantivos → clases/interfaces candidatas)
- ¿Cuáles son los comportamientos? (verbos → métodos candidatos)
- ¿Qué restricciones impone el enunciado? (duplicados, orden, límites, excepciones)

**Eficiencia**
- ¿Cuál es el tamaño de entrada `n`? ¿Se conoce de antemano?
- ¿Hay búsquedas o verificaciones de existencia? → `HashSet` O(1)
- ¿Hay conteos o agrupaciones? → `HashMap` O(1)
- ¿Se necesita orden? → `TreeMap` o `Collections.sort()`
- ¿Riesgo de bucles anidados O(N²)? → Rediseñar con `HashMap`
- ¿Concatenación de strings en bucles? → `StringBuilder`
- ¿Tamaño conocido? → Pre-dimensionar colecciones

**Dependencias para testing**
- ¿Qué componentes son externos o no deterministas? (I/O, `Random`, BD, red)
- Cada uno es candidato a `@Mock` en los tests

**Casos de prueba identificados**
- Happy path principal
- Edge case vacío / nulo / un elemento
- Edge cases de límite (máximo, mínimo, negativo)
- Excepciones que debe lanzar el sistema

Si hay ambigüedades, listarlas, proponer la interpretación más razonable y esperar confirmación.

---

## Paso 2 — Diseño de arquitectura 🔴

Presentar al usuario el esquema de clases antes de codificar:

```
<<interface>> Contrato
      └── ClaseConcreta  ──has-a──►  Colaboradora
                              ↑
                         (inyectada por constructor)
```

Declarar explícitamente:
- Qué clase tiene qué responsabilidad (SRP verificado)
- Qué dependencias se inyectan por constructor
- Qué colección se usa para cada dato y por qué
- Qué casos de test se van a cubrir

---

## Paso 3 — Codificación

Generar el código siguiendo las reglas de `rules/java-code-rules.md`.

**Formato de documentación en métodos no triviales:**
```java
/**
 * [Descripción del método]
 *
 * Time:     O(N) — [justificación]
 * Space:    O(K) — [justificación]
 * Trade-off: [memoria vs velocidad, legibilidad vs rendimiento, etc.]
 */
```

**Plantilla de inyección de dependencias:**
```java
public class MiServicio {
    private final MiRepositorio repo;   // interfaz
    private final Random random;        // inyectado

    public MiServicio(MiRepositorio repo, Random random) {
        this.repo = repo;
        this.random = random;
    }
}
```

**Referencia de colecciones y algoritmos:**

Colecciones:
```java
// Existencia O(1)
Set<String> vistos = new HashSet<>();

// Conteo O(1) por operación
Map<String, Integer> conteo = new HashMap<>(expectedSize, 0.75f);
for (String e : lista) conteo.merge(e, 1, Integer::sum);

// Orden dinámico O(log N)
PriorityQueue<Jugador> turnos = new PriorityQueue<>(
    Comparator.comparingInt(Jugador::getPuntos).reversed()
);
```

Ordenamiento:
```java
Collections.sort(lista);                                      // TimSort, estable
lista.sort(Comparator.comparing(Obj::getCampoA)
           .thenComparing(Obj::getCampoB));                   // múltiples criterios
Arrays.sort(arreglo);                                         // primitivos
```

Búsqueda:
```java
int idx = Arrays.binarySearch(arregloOrdenado, objetivo);     // O(log N)
int mid = lo + (hi - lo) / 2;                                 // sin overflow
```

Mezcla:
```java
Collections.shuffle(lista);                   // Fisher-Yates O(N)
Collections.shuffle(lista, new Random(42));   // seed fijo para tests
```

Programación dinámica:
```java
// Top-Down: recursión + caché (Time O(N), Space O(N))
Map<Integer, Long> memo = new HashMap<>();
long resolver(int n) {
    return memo.computeIfAbsent(n, k -> resolver(k-1) + resolver(k-2));
}

// Bottom-Up: iterativo preferido en Java (evita StackOverflow, Space O(1))
long prev2 = 0, prev1 = 1;
for (int i = 2; i <= n; i++) {
    long curr = prev1 + prev2; prev2 = prev1; prev1 = curr;
}
```

---

## Paso 4 — Testing

**Plantilla de clase de test:**
```java
@ExtendWith(MockitoExtension.class)
class MiServicioTest {

    @Mock
    private DependenciaExterna dep;

    @InjectMocks
    private MiServicio servicio;

    @Test
    @DisplayName("método devuelve valor correcto con entrada válida")
    void metodo_entradaValida_devuelveEsperado() {
        // Arrange
        when(dep.obtener()).thenReturn(List.of("x", "y"));

        // Act
        var resultado = servicio.metodo();

        // Assert
        assertEquals(2, resultado.size());
        verify(dep, times(1)).obtener(); // solo si la interacción ES el comportamiento
    }

    @Test
    @DisplayName("método lanza excepción con entrada nula")
    void metodo_entradaNula_lanzaExcepcion() {
        // Arrange — (no se necesita mock)

        // Act + Assert
        assertThrows(IllegalArgumentException.class,
            () -> servicio.metodo(null));
    }
}
```

Casos a cubrir por cada método de lógica de negocio:

| Tipo | Descripción |
|---|---|
| Happy path | Entrada válida, resultado esperado normal |
| Edge case vacío | Colección vacía, string vacío, valor 0 |
| Edge case límite | Un elemento, máximo permitido, negativo |
| Excepción | `assertThrows` con el tipo exacto |

---

## Paso 5 — Checklist de cierre

El agente recorre este checklist ítem por ítem y reporta el estado de cada uno antes de dar el entregable por terminado.

**Diseño**
- [ ] Cada clase tiene una sola responsabilidad (SRP)
- [ ] Sin `Scanner`/`System.out` en clases de lógica de negocio
- [ ] Todas las dependencias testeables se inyectan por constructor
- [ ] Todas las dependencias inyectables están detrás de una interfaz

**Eficiencia**
- [ ] Sin bucles O(N²) donde `HashMap`/`HashSet` alcanzaría
- [ ] Sin múltiples pasadas donde una sola es suficiente
- [ ] Sin concatenación de `String` en bucles
- [ ] Pre-dimensionamiento aplicado donde el tamaño era conocido
- [ ] Ordenamiento con `Collections.sort()` / `Arrays.sort()`, no manual
- [ ] Mezcla con `Collections.shuffle()`, no manual
- [ ] Punto medio con `lo + (hi - lo) / 2`
- [ ] Todo método no trivial tiene `Time:`, `Space:`, `Trade-off:`

**Testing**
- [ ] Al menos un test por cada método de lógica de negocio
- [ ] Cada test tiene comentarios `// Arrange`, `// Act`, `// Assert`
- [ ] Happy path + edge cases vacíos + edge cases límite + excepciones cubiertos
- [ ] Dependencias externas mockeadas con `@Mock` / `@InjectMocks`
- [ ] Cobertura estimada ≥ 80%
- [ ] `mvn test` pasa en verde
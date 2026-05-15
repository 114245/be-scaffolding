---
description: "Reglas estructurales y de diseño obligatorias para código Java"
globs: "src/**/*.java"
alwaysApply: true
---

# rules/java-code-rules.md — Reglas de código Java

Estas reglas son **no negociables**. El agente debe detectarlas en su propio output y corregirlas antes de entregar cualquier artefacto.

---

## Diseño y arquitectura

- **SRP**: una clase = una razón para cambiar. `Scanner`, `System.out` y `System.in` nunca aparecen en clases de lógica de negocio.
- **DIP**: toda dependencia que deba ser testeable se recibe por constructor como interfaz, nunca se instancia internamente con `new`.
- **Composición sobre herencia**: preferir `has-a` sobre `is-a` salvo que el enunciado lo exija.
- Toda dependencia inyectable (BD, `Random`, servicios externos) debe estar detrás de una interfaz.
- Atributos siempre `private`.

## Colecciones — selección obligatoria

| Necesidad | Usar | Prohibido |
|---|---|---|
| Verificar existencia | `HashSet` O(1) | búsqueda lineal en lista |
| Contar / agrupar | `HashMap<K,V>` O(1) | dos `for` anidados |
| Claves ordenadas | `TreeMap` O(log N) | ordenar manualmente |
| Lista general | `ArrayList` | `LinkedList` para acceso aleatorio |
| Prioridades / turnos | `PriorityQueue` | lista + sort repetido |

Si el tamaño es conocido, pre-dimensionar:
```java
new HashMap<>(expectedSize, 0.75f);
new ArrayList<>(expectedSize);
```

Para operaciones matemáticas intensivas, usar primitivos (`int[]`) en lugar de wrappers (`List<Integer>`).

## Algoritmos — lo que nunca se hace a mano

- **Ordenamiento manual** (bubble, selection, insertion sort): prohibido salvo ejercicio educativo explícito. Usar `Collections.sort()` (TimSort, estable) o `Arrays.sort()`.
- **Mezcla aleatoria manual**: prohibido. Usar `Collections.shuffle()` (Fisher-Yates, O(N)).
- **Búsqueda binaria manual**: usar `Arrays.binarySearch()`.
- **Bucles O(N²)** para conteos o validaciones de membresía: prohibido. Usar `HashMap`/`HashSet`.
- **Múltiples pasadas** sobre la misma colección donde una sola alcanza: prohibido.
- **Concatenación de `String` en bucles**: prohibido. Usar `StringBuilder`.
- **Punto medio sin protección de overflow**: prohibido `(lo + hi) / 2`. Usar `lo + (hi - lo) / 2`.

## Testing — estructura obligatoria

- Cada test sigue el patrón **AAA** con comentarios de sección: `// Arrange`, `// Act`, `// Assert`.
- El bloque `Act` ejecuta el método bajo prueba **una sola vez**.
- `verify()` solo cuando la interacción con el mock ES el comportamiento a probar, no como duplicación de un `when().thenReturn()`.
- Tests anónimos o sin `@DisplayName` están permitidos pero el nombre del método debe seguir el patrón `metodo_escenario_resultado`.

## Antipatrones con código de referencia

```java
// ❌ Dependencia oculta — no inyectable
public class Servicio {
    private Random r = new Random();
    private Repo repo = new RepoImpl();
}

// ❌ I/O en lógica de negocio
public void procesar() {
    Scanner sc = new Scanner(System.in);   // separar en clase de presentación
    System.out.println(calcular());
}

// ❌ O(N²) innecesario
for (String a : lista)
    for (String b : lista)
        if (a.equals(b)) count++;          // usar HashMap en su lugar

// ❌ Ordenamiento manual
for (int i = 0; i < n - 1; i++)
    for (int j = 0; j < n - i - 1; j++)
        if (arr[j] > arr[j+1]) { ... }    // usar Collections.sort()

// ❌ Concatenación en bucle
String r = "";
for (String s : lista) r += s + ", ";     // usar StringBuilder

// ❌ Overflow en punto medio
int mid = (lo + hi) / 2;                  // usar lo + (hi - lo) / 2

// ❌ LinkedList para acceso aleatorio
List<Item> items = new LinkedList<>();
items.get(42);                             // O(N) — usar ArrayList

// ❌ Test sin estructura AAA
@Test
void test1() { assertEquals(5, srv.metodo(lista)); }
```
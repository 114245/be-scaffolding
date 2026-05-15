---
name: game-algorithms
description: "Algoritmos para matrices, grafos, caminos mínimos y BFS/DFS. Usar solo si el problema trata de grillas, tableros o vecindad."
---

# skills/game-algorithms.md — Algoritmos para Juegos y Grillas

Este skill se carga **únicamente cuando el problema involucra grillas, tableros, laberintos o grafos**. Para mecánicas de cartas sin movimiento espacial (mezcla, validación de manos, turnos), los algoritmos necesarios ya están en `java-dev-workflow.md`.

**Señales en el enunciado que activan este skill:**
- "tablero N×M", "grilla", "laberinto", "camino más corto"
- "movimiento entre celdas", "celdas adyacentes", "8-vecindad", "4-vecindad"
- "alcanzable desde", "mínimo de pasos", "propagación"
- "zonas conectadas", "componentes", "región"

---

## Cuándo usar cada algoritmo

| Problema | Algoritmo | Complejidad |
|---|---|---|
| Camino más corto en grafo **sin pesos** | BFS | O(V + E) |
| Camino más corto en grafo **con pesos** | Dijkstra | O((V + E) log V) |
| Explorar / marcar zonas conectadas | BFS o DFS | O(V + E) |
| Orden de turnos dinámico por prioridad | `PriorityQueue` | O(log N) por operación |
| Validar mano / contar frecuencias | `HashMap` una pasada | O(N) |
| Mezclar mazo | `Collections.shuffle()` | O(N) |

En una grilla N×M: V = N×M celdas, E ≤ 4×N×M aristas (4-vecindad) o ≤ 8×N×M (8-vecindad).

---

## BFS — Camino más corto sin pesos / exploración

Usar cuando todas las aristas tienen el mismo costo (o costo 1), o cuando solo interesa alcanzabilidad.

```java
/**
 * BFS desde origen hasta destino en una grilla.
 *
 * Time:     O(N*M) — cada celda se visita como máximo una vez
 * Space:    O(N*M) — cola y matriz de visitados
 * Trade-off: garantiza camino mínimo en grafos sin pesos;
 *            no sirve cuando las aristas tienen costos distintos
 */
public int bfs(int[][] grilla, int[] origen, int[] destino) {
    int filas = grilla.length;
    int cols  = grilla[0].length;

    // 4-vecindad: arriba, abajo, izquierda, derecha
    int[][] dirs = {{-1,0},{1,0},{0,-1},{0,1}};

    boolean[][] visitado = new boolean[filas][cols];
    Queue<int[]> cola = new LinkedList<>();

    cola.offer(new int[]{origen[0], origen[1], 0}); // {fila, col, pasos}
    visitado[origen[0]][origen[1]] = true;

    while (!cola.isEmpty()) {
        int[] actual = cola.poll();
        int f = actual[0], c = actual[1], pasos = actual[2];

        if (f == destino[0] && c == destino[1]) return pasos;

        for (int[] d : dirs) {
            int nf = f + d[0], nc = c + d[1];
            if (nf >= 0 && nf < filas && nc >= 0 && nc < cols
                    && !visitado[nf][nc] && grilla[nf][nc] != BLOQUEADO) {
                visitado[nf][nc] = true;
                cola.offer(new int[]{nf, nc, pasos + 1});
            }
        }
    }
    return -1; // destino inalcanzable
}
```

**Para 8-vecindad** (incluir diagonales), reemplazar `dirs` por:
```java
int[][] dirs = {{-1,-1},{-1,0},{-1,1},{0,-1},{0,1},{1,-1},{1,0},{1,1}};
```

**Para marcar zonas conectadas** (flood fill / componentes):
```java
// Mismo patrón BFS pero sin destino; marcar todos los alcanzables
// Time: O(N*M)  Space: O(N*M)
void marcarZona(int[][] grilla, boolean[][] visitado, int fi, int ci) {
    Queue<int[]> cola = new LinkedList<>();
    cola.offer(new int[]{fi, ci});
    visitado[fi][ci] = true;

    while (!cola.isEmpty()) {
        int[] actual = cola.poll();
        for (int[] d : dirs) {
            int nf = actual[0] + d[0], nc = actual[1] + d[1];
            if (dentroDeGrilla(nf, nc, grilla) && !visitado[nf][nc]
                    && mismaZona(grilla, actual, nf, nc)) {
                visitado[nf][nc] = true;
                cola.offer(new int[]{nf, nc});
            }
        }
    }
}
```

---

## Dijkstra — Camino más corto con pesos distintos

Usar cuando moverse entre celdas tiene costos diferentes (terreno, penalizaciones, bonus).

```java
/**
 * Dijkstra desde origen en una grilla con costos variables.
 *
 * Time:     O(N*M * log(N*M)) — PriorityQueue con (N*M) nodos
 * Space:    O(N*M) — tabla de distancias + cola de prioridad
 * Trade-off: más lento que BFS pero correcto con pesos heterogéneos;
 *            requiere que todos los pesos sean >= 0
 */
public int[][] dijkstra(int[][] costos, int[] origen) {
    int filas = costos.length;
    int cols  = costos[0].length;
    int[][] dirs = {{-1,0},{1,0},{0,-1},{0,1}};

    int[][] dist = new int[filas][cols];
    for (int[] fila : dist) Arrays.fill(fila, Integer.MAX_VALUE);
    dist[origen[0]][origen[1]] = 0;

    // PriorityQueue ordena por distancia acumulada (min-heap)
    // Time:     O(log N) por offer/poll
    // Trade-off: memoria extra a cambio de O(1) acceso al mínimo
    PriorityQueue<int[]> pq = new PriorityQueue<>(
        Comparator.comparingInt(a -> a[2])  // {fila, col, distancia}
    );
    pq.offer(new int[]{origen[0], origen[1], 0});

    while (!pq.isEmpty()) {
        int[] actual = pq.poll();
        int f = actual[0], c = actual[1], d = actual[2];

        if (d > dist[f][c]) continue; // nodo obsoleto en la cola

        for (int[] dir : dirs) {
            int nf = f + dir[0], nc = c + dir[1];
            if (nf < 0 || nf >= filas || nc < 0 || nc >= cols) continue;

            int nuevaDist = dist[f][c] + costos[nf][nc];
            if (nuevaDist < dist[nf][nc]) {
                dist[nf][nc] = nuevaDist;
                pq.offer(new int[]{nf, nc, nuevaDist});
            }
        }
    }
    return dist; // dist[f][c] = costo mínimo desde origen hasta (f,c)
}
```

---

## PriorityQueue — Turnos dinámicos por prioridad

Usar cuando el orden de los jugadores/actores cambia en runtime (puntos, velocidad, iniciativa).

```java
/**
 * Gestión de turnos con prioridad dinámica.
 *
 * Time:     O(log N) por inserción/extracción
 * Space:    O(N) — N jugadores en la cola
 * Trade-off: más flexible que una lista ordenada;
 *            el orden se recalcula automáticamente al cambiar prioridades
 */
PriorityQueue<Jugador> turnos = new PriorityQueue<>(
    Comparator.comparingInt(Jugador::getIniciativa).reversed() // mayor primero
);

// Actualizar prioridad: extraer, modificar, reinsertar
Jugador j = turnos.poll();
j.modificarIniciativa(delta);
turnos.offer(j);
```

---

## Checklist de cierre para problemas con grillas

Además del checklist general de `java-dev-workflow.md`, verificar:

- [ ] La matriz de `visitado` se inicializa antes de cada BFS/DFS (no reutilizar entre llamadas)
- [ ] Los límites de la grilla se validan antes de acceder a `grilla[nf][nc]` (evitar `ArrayIndexOutOfBoundsException`)
- [ ] Se usa BFS (no DFS) cuando se necesita el camino **mínimo**
- [ ] Se usa Dijkstra (no BFS) cuando los costos de movimiento son **distintos**
- [ ] La `PriorityQueue` de Dijkstra descarta nodos obsoletos con `if (d > dist[f][c]) continue`
- [ ] Los tests cubren: celda de origen = destino, destino inalcanzable, grilla de 1×1, grilla sin obstáculos
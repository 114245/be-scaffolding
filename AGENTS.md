# AGENTS.md — Proyecto Java / Maven

## Stack y entorno

- **Lenguaje**: Java 21
- **Build tool**: Maven
- **Testing**: JUnit 5 + Mockito 5
- **Servidor de pruebas**: `maven-surefire-plugin`

## Setup inicial

```bash
# Instalar dependencias y compilar
mvn install

# Solo compilar sin tests
mvn compile

# Limpiar artefactos anteriores
mvn clean
```

## Comandos de desarrollo frecuentes

```bash
# Ejecutar todos los tests
mvn test

# Ejecutar un test específico
mvn test -Dtest=NombreClaseTest

# Ejecutar un método específico
mvn test -Dtest=NombreClaseTest#nombreMetodo

# Limpiar y compilar desde cero
mvn clean compile

# Limpiar, compilar y testear
mvn clean test
```

## Estructura de carpetas (estándar Maven)

```
src/
  main/java/[paquete]/
    model/       ← entidades del dominio (POJOs, records, enums)
    service/     ← lógica de negocio pura, sin I/O
    repository/  ← acceso a datos (si aplica)
    util/        ← helpers estáticos, constantes
  test/java/[paquete]/
    [Clase]Test.java   ← un archivo de test por clase de servicio
pom.xml
```

## Dependencias mínimas (pom.xml)

```xml
<properties>
  <maven.compiler.source>21</maven.compiler.source>
  <maven.compiler.target>21</maven.compiler.target>
</properties>

<dependencies>
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-engine</artifactId>
    <version>5.8.1</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.11.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.3.1</version>
    <scope>test</scope>
</dependency>
</dependencies>

<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-surefire-plugin</artifactId>
      <version>3.1.2</version>
    </plugin>
  </plugins>
</build>
```

## Convenciones de nomenclatura

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clases | PascalCase | `MazoService` |
| Métodos y variables | camelCase | `calcularPuntaje()` |
| Constantes | UPPER_SNAKE_CASE | `MAX_CARTAS_MANO` |
| Paquetes | lowercase | `com.proyecto.service` |
| Archivos de test | `[Clase]Test` | `MazoServiceTest` |

## Convenciones de código

- Un archivo de test por cada clase de servicio
- Cobertura mínima de tests: **80%**
- Todo método no trivial documenta `Time:`, `Space:` y `Trade-off:` en su Javadoc
- Atributos siempre `private`; getters/setters solo si los requiere el test o el enunciado

## Testing: qué debe pasar antes de considerar el trabajo terminado

- `mvn test` pasa en verde sin errores de compilación
- Se cubren: happy path, edge cases (vacío, límite) y excepciones para cada método de lógica
- Las dependencias externas (BD, `Random`, I/O) están mockeadas con Mockito

## Archivos que no se deben modificar manualmente

- `target/` — carpeta generada por Maven, nunca editar
- `.class` — bytecode compilado, nunca editar

## Recursos adicionales

- **Rules**: ver `.agent/rules/java-code-rules.md` — prohibiciones concretas de sintaxis y patrones
- **Skill (general)**: ver `.agent/skills/java-dev-workflow/SKILL.md` — flujo completo de análisis, diseño, codificación y verificación
- **Skill (grillas y grafos)**: ver `.agent/skills/game-algorithms/SKILL.md` — cargar **solo** cuando el problema involucra tableros, movimiento entre celdas, camino mínimo o zonas conectadas
- **Metodología**: ver `METODOLOGIA.md` — cómo preparar prompts y trabajar con el agente en problemas nuevos
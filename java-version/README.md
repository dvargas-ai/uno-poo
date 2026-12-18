# UNO: versión Java (1er parcial)

Implementación orientada a objetos original del juego UNO en Java.
Es la versión del **primer parcial**: juega **una sola partida por ejecución** y
**no tiene la función de guardar y reanudar** (se agregó después, en la versión de Python).

Consulta el [README principal](../README.md) para ver la descripción completa del proyecto,
el diagrama UML y la comparación Java → Python.

## Requisitos

- JDK 17 o superior (`javac` y `java` en el PATH).

## Compilar y ejecutar

Desde la carpeta `java-version/`:

```bash
javac -d out -sourcepath src src/uno/Main.java
java -cp out uno.Main
```

`-sourcepath src` permite que el compilador encuentre y compile automáticamente todas las
clases del paquete `uno`. **No** compiles `Main.java` solo: depende de las
demás clases.

## Estructura

```
src/uno/
├── Main.java              # Punto de entrada
├── models/
│   ├── Card.java
│   ├── Deck.java
│   └── Player.java
└── game/
    └── UnoGame.java       # Lógica del juego, turnos y reglas
```

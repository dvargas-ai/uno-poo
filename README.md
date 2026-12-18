# Juego UNO: Java y Python (POO)

Implementación por consola del clásico juego de cartas **UNO**, hecha para la materia
de **Programación Orientada a Objetos** a lo largo de dos parciales:

- **1er parcial (Java):** la implementación orientada a objetos original.
- **2do parcial (Python):** el mismo juego migrado a Python, **más una nueva función
  para guardar y reanudar partidas**.

Este repositorio mantiene **las dos versiones lado a lado** para que se pueda seguir
de principio a fin la evolución de Java a Python.

> **EN:** Console UNO game written in Java and then migrated to Python for an Object-Oriented Programming course. The Python version adds saving and resuming games.

## Equipo

- Aaron Lopez
- Damián Vargas
- Francisco Quezada

**Materia:** Programación Orientada a Objetos

### Mi parte: la versión en Python

Me encargué de la **versión en Python** (2do parcial), en [`python-version/`](python-version):

- **La migración de Java a Python** de todo el diseño orientado a objetos (`Card`, `Deck`, `Player`, `UnoGame`), adaptándolo a Python: `dataclass`, anotaciones de tipo y paquetes separados para modelos, lógica del juego y persistencia.
- **La función nueva de guardar y reanudar partidas** con `pickle` (`persistence/storage.py`): la partida se guarda después de cada turno, se ofrece reanudarla al iniciar y el archivo se borra al terminar.
- **El menú de inicio** (`main.py`), el lanzador `run.py` y la documentación del diseño en [`docs/STRUCTURE.md`](python-version/docs/STRUCTURE.md).

## Organización del repositorio

```
.
├── README.md
├── .vscode/            # configuración del botón Run
├── java-version/       # 1er parcial: Java (sin guardado)
│   ├── README.md
│   └── src/uno/
│       ├── Main.java
│       ├── models/{Card,Deck,Player}.java
│       └── game/UnoGame.java
└── python-version/     # 2do parcial: Python (con guardado y reanudación)
    ├── README.md
    ├── run.py
    ├── docs/STRUCTURE.md
    └── src/uno/
        ├── main.py
        ├── models/{card,deck,player}.py
        ├── game/uno_game.py
        └── persistence/storage.py
```

## Las dos versiones

| Versión | Parcial | Lenguaje | Guardar/reanudar |
|---------|---------|----------|------------------|
| Java    | 1ro     | Java 17+ | No               |
| Python  | 2do     | Python 3.10+ | Sí (`pickle`) |

Las dos comparten **el mismo diseño orientado a objetos** (`Card`, `Deck`, `Player`,
`UnoGame`) y las mismas reglas. La versión en Python agrega un módulo `persistence`
que serializa la partida después de cada turno, para poder continuarla más tarde.

## Cómo ejecutarlo

### Versión Java (1er parcial)

```bash
cd java-version
javac -d out -sourcepath src src/uno/Main.java
java -cp out uno.Main
```

### Versión Python (2do parcial)

```bash
cd python-version
python run.py
```

> **Botón "Run" de VS Code:** el repo incluye un `.vscode/settings.json` que
> configura la extensión *Code Runner* para que el botón Run compile y ejecute
> bien cada versión. Si ejecutas los archivos a mano, usa los comandos de arriba
> (**no** ejecutes `main.py` ni `Main.java` por separado).

## Cómo se juega

- Juegas contra la **computadora**. Cada jugador empieza con **7 cartas**.
- En tu turno se muestra tu mano numerada; escribe el **índice** de la carta que
  quieres jugar.
- Una carta es válida si **coincide en color o en número/símbolo** con la carta
  de la mesa.
- Si no tienes jugada válida, robas una carta y pierdes el turno.
- Gana el primero que se **quede sin cartas**.

### Cartas

| Símbolo | Significado            |
|---------|------------------------|
| `0`-`9` | Carta de número        |
| `^`     | Salta el turno         |
| `&`     | Reversa                |
| `%`     | Cambio de color        |
| `+2`    | El rival roba 2        |
| `+4`    | El rival roba 4        |

Colores: **R** (rojo), **Y** (amarillo), **G** (verde), **B** (azul), **W** (negro/comodín).

## Diagrama de clases (UML)

El diseño es idéntico en los dos lenguajes.

```mermaid
classDiagram
    class Card {
        +String color
        +String value
        +isNumber() bool
        +isWild() bool
        +toString() String
    }

    class Deck {
        -List~Card~ cards
        +draw() Card
        +isEmpty() bool
        +size() int
        +show()
    }

    class Player {
        +String name
        -List~Card~ hand
        +addCard(card)
        +playCard(index) Card
        +handSize() int
        +showHand()
    }

    class UnoGame {
        -Deck deck
        -Player player1
        -Player player2
        -Card tableCard
        -String currentColor
        +play()
        -dealCards()
        -isValidPlay(card) bool
        -humanTurn(player) bool
        -computerTurn(player) bool
        -applyEffect(card, player)
    }

    UnoGame "1" *-- "1" Deck : compone
    UnoGame "1" *-- "2" Player : compone
    Deck "1" o-- "*" Card : contiene
    Player "1" o-- "*" Card : mano
```

> GitHub dibuja este diagrama automáticamente al ver el README.

## De Java a Python

Estas son las principales diferencias aplicadas en la migración (2do parcial):

| Concepto                    | Java                                    | Python                                  |
|-----------------------------|-----------------------------------------|-----------------------------------------|
| Definición de clase         | `public class Card { ... }`             | `class Card:`                           |
| Atributos + getters/setters | Atributos privados + métodos `getX()`   | Atributos directos / `@dataclass`       |
| Constructor                 | `public Card(String color) { ... }`     | `def __init__(self, color):`            |
| Tipado                      | Estático y obligatorio (`String color`) | Dinámico, con anotaciones de tipo opcionales |
| Listas                      | `ArrayList<Card>`                       | `list[Card]`                            |
| Referencia a la instancia   | `this`                                  | `self` (explícito en cada método)       |
| Entrada por consola         | `Scanner.nextLine()`                    | `input()`                               |
| Serialización (guardado)    | (no implementado en el 1er parcial)     | módulo `pickle`                         |
| Punto de entrada            | `public static void main(String[])`     | `if __name__ == "__main__":`            |
| Imprimir                    | `System.out.println(...)`               | `print(...)`                            |

**La función agregada en la versión de Python** fue **guardar y reanudar una partida**
(`python-version/src/uno/persistence/storage.py`), implementada con `pickle`.

## Conceptos de POO aplicados

- **Encapsulamiento:** cada clase maneja su propio estado (la mano del `Player`, las
  cartas del `Deck`).
- **Abstracción:** `Card`, `Deck` y `Player` modelan entidades reales del juego con
  métodos claros.
- **Composición:** `UnoGame` está compuesto por un `Deck` y dos objetos `Player`.
- **Separación de responsabilidades:** los modelos, la lógica del juego y (en Python)
  la persistencia viven en paquetes separados.

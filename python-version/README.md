# UNO: versión Python (2do parcial)

El juego UNO migrado de Java a Python, **más una nueva función para guardar y reanudar partidas**.
Es la versión del **segundo parcial**: la partida se guarda automáticamente después de
cada turno, así que una partida en curso se puede continuar más tarde.

Consulta el [README principal](../README.md) para ver la descripción completa del proyecto,
el diagrama UML y la comparación Java → Python.

## Requisitos

- Python 3.10 o superior (solo la biblioteca estándar, sin dependencias externas).

## Cómo ejecutarlo

```bash
python run.py
```

## Cómo se juega

- Juegas contra la **computadora**. Cada jugador empieza con **7 cartas**.
- En tu turno se muestra tu mano numerada; escribe el **índice** de la carta que
  quieres jugar.
- Una carta es válida si **coincide en color o en número/símbolo** con la carta
  de la mesa.
- Si no tienes jugada válida, robas una carta y pierdes el turno.
- Gana el primero que se **quede sin cartas**.

## Guardar la partida

La partida se guarda automáticamente después de cada turno en `savegame.dat` usando el
módulo `pickle`. Al iniciar el juego, si existe una partida guardada, te ofrece
reanudarla. Cuando la partida termina, el archivo se borra automáticamente.

## Estructura

```
run.py                    # Lanzador (python run.py)
docs/STRUCTURE.md         # Explicación del diseño orientado a objetos
src/uno/
├── main.py               # Menú de inicio: partida nueva o reanudar
├── models/               # card.py, deck.py, player.py
├── game/                 # uno_game.py
└── persistence/          # storage.py (guardar/cargar)
```

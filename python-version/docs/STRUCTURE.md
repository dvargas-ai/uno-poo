# Diseño orientado a objetos

Este documento describe las clases del proyecto y cómo se relacionan.

## Clases

### `Card` (`src/uno/models/card.py`)
Modela una carta con `color` y `value`. Está implementada como `dataclass`.
- `is_number()` / `is_wild()`: clasifican la carta.

### `Deck` (`src/uno/models/deck.py`)
Mazo de cartas. Se construye con todas las cartas y se baraja automáticamente.
- `draw()`: entrega la carta de arriba.
- `is_empty()`, `size()`.

### `Player` (`src/uno/models/player.py`)
Representa a un jugador (humano o computadora) y su mano.
- `add_card()`, `play_card()`, `show_hand()`.

### `UnoGame` (`src/uno/game/uno_game.py`)
Controla toda la partida: el reparto, los turnos, la validación de jugadas, los efectos de
las cartas (salto, +2, +4, cambio de color) y el fin del juego.

### Persistencia (`src/uno/persistence/storage.py`)
Funciones para guardar y cargar el estado de la partida con `pickle`:
`save_game`, `load_game`, `game_exists`, `delete_game`.

## Relaciones (composición)

```
UnoGame
 |-- Deck             (1)
 |     |-- Card       (*)
 |-- Player           (2)
       |-- Card       (mano, *)
```

`UnoGame` usa el módulo de persistencia para guardar su estado después de cada turno.

## Flujo del juego

1. `main.py` revisa si hay una partida guardada y ofrece reanudarla.
2. `UnoGame` reparte las cartas y pone la carta inicial en la mesa.
3. Los turnos se alternan (humano <-> computadora) hasta que alguien se queda sin cartas.
   Después de cada turno se guarda la partida.
4. Al terminar, se anuncia al ganador y se borra el archivo de guardado.

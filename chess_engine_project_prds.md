# Chess Engine Project PRDs

## Person A: Chess Core / Rules Engine

### Mission

Build the underlying chess world: pieces, board state, and movement
rules.

The goal is that another developer can ask:

"What moves are possible from this position?"

and the core engine answers correctly.

------------------------------------------------------------------------

## Deliverables

### 1. Board Representation

Create:

`src/board.py`

Responsibilities: - Store the current chess position - Place pieces -
Move pieces - Remove captured pieces - Print/display the board

Suggested API:

``` python
class Board:
    def get_piece(position):
        pass

    def set_piece(position, piece):
        pass

    def move_piece(start, end):
        pass

    def setup_initial_position():
        pass
```

------------------------------------------------------------------------

### 2. Piece System

Folder:

    src/pieces/

    piece.py
    pawn.py
    rook.py
    bishop.py
    knight.py
    queen.py
    king.py

Base class:

``` python
class Piece:
    color
    position

    generate_moves(board)
```

Implement: - Pawn movement - Knight movement - Bishop movement - Rook
movement - Queen movement - King movement

Do not handle yet: - check - checkmate - castling - en passant

------------------------------------------------------------------------

### 3. Move Object

Create:

`src/move.py`

Represents a chess move.

Stores: - start position - end position - captured piece - moved piece

Needed later for undo/search.

------------------------------------------------------------------------

### 4. Tests

Create tests for: - Knight movement - Bishop blocking - Pawn movement -
Rook movement - Queen movement

------------------------------------------------------------------------

## Definition of Done

Example:

``` python
board = Board()

knight = board.get_piece("g1")

knight.generate_moves(board)
```

Returns valid knight moves.

------------------------------------------------------------------------

# Person B: Game System / Interface / Engine Skeleton

## Mission

Build the system around the chess rules so a human can play.

------------------------------------------------------------------------

## Deliverables

### 1. Game Controller

Create:

`src/game.py`

Responsibilities: - Track turns - Ask for moves - Apply moves - Detect
game ending

------------------------------------------------------------------------

### 2. Player System

Create:

`src/player.py`

Base:

``` python
class Player:
    color

    choose_move(board)
```

Human player: - Takes input

Engine player: - Placeholder random moves

------------------------------------------------------------------------

### 3. Terminal UI

Create:

`src/ui.py`

Responsibilities: - Display board - Receive moves - Show game state

Example:

    Move:
    > e2e4

------------------------------------------------------------------------

### 4. Evaluation Skeleton

Create:

    engine/
        evaluator.py
        engine.py

Implement:

``` python
evaluate(board)
```

Returns a score:

Positive = White advantage

Negative = Black advantage

Start with material count only.

------------------------------------------------------------------------

### 5. Tests

Test: - Game starts - Turns alternate - Invalid moves fail - Game ends

------------------------------------------------------------------------

## Definition of Done

Run:

    python main.py

and play:

    White:
    e2e4

    Black:
    g8f6

    White:
    d2d4

------------------------------------------------------------------------

# Shared Integration Contract

Everyone uses:

``` python
board.make_move(move)

board.undo_move(move)

board.get_piece(square)

board.get_all_moves(color)
```

Avoid directly modifying board internals.

------------------------------------------------------------------------

# First Sprint Goal

After merging:

Human vs Human chess works in the terminal.

Next: - Human vs dumb AI - Material evaluation - Minimax - Alpha-beta
pruning

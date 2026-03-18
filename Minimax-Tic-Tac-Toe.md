```jai
// =============================================================================
//  Tic-Tac-Toe with AI (Minimax + Alpha-Beta Pruning)
//  Written in the Jai Programming Language
// =============================================================================
//
//  Build & Run:
//      jai tictactoe.jai        (compiles to a native executable)
//      ./tictactoe              (Linux/macOS)
//      tictactoe.exe            (Windows)
//
// =============================================================================

#import "Basic";   // print, read_entire_file, etc.

#if OS == .WINDOWS {
    #import "Windows";
    kernel32 :: #system_library "kernel32";
    ReadConsoleA  :: (hConsoleHandle: HANDLE, buff : *u8, 
                      chars_to_read : s32,  chars_read : *s32,
                      lpInputControl := *void ) -> bool #foreign kernel32;
} else {
    #import "POSIX";
}
// -----------------------------------------------------------------------------
//  Constants
// -----------------------------------------------------------------------------

BOARD_SIZE  :: 9;   // 3x3 = 9 cells
EMPTY       :: 0;
PLAYER_X    :: 1;   // Human
PLAYER_O    :: -1;  // AI

// Win conditions: every possible winning line (row, col, diagonal)
WIN_LINES :: int.[
    0, 1, 2,   // top row
    3, 4, 5,   // middle row
    6, 7, 8,   // bottom row
    0, 3, 6,   // left column
    1, 4, 7,   // middle column
    2, 5, 8,   // right column
    0, 4, 8,   // diagonal top-left -> bottom-right
    2, 4, 6,   // diagonal top-right -> bottom-left
];

// -----------------------------------------------------------------------------
//  Data Structures
// -----------------------------------------------------------------------------

// In Jai, structs are plain data containers — no member functions, no
// constructors. Everything is a plain procedural function operating on data.
Board :: struct {
    cells: [BOARD_SIZE] int;  // Static array of 9 ints, all zero-initialised
}

// -----------------------------------------------------------------------------
//  Board Utilities
// -----------------------------------------------------------------------------

// Jai procedures use  ::  to define a constant (the function itself).
// Parameters: name: Type  — types come after names, just like variable declarations.
// Return type comes after  ->
print_board :: (board: Board) {
    print("\n");
    for row: 0..2 {
        for col: 0..2 {
            idx   := row * 3 + col;
            cell  := board.cells[idx];

            // ifx is Jai's ternary operator:  ifx condition then_val else else_val
            symbol: string;
            if cell == PLAYER_X then {
                symbol = "X";
            } else if cell == PLAYER_O then {
                symbol = "O";
            } else {
                symbol = tprint("%", idx + 1);
            }

            print(" %", symbol);

            // Print column separators
            if col < 2  print(" |");
        }
        print("\n");
        if row < 2  print("---+---+---\n");
    }
    print("\n");
}

// Check if a particular player has won.
// Returns true if any winning line belongs entirely to 'player'.
check_winner :: (board: Board, player: int) -> bool {
    // Iterate over every group of 3 indices that form a winning line.
    // WIN_LINES has 8 lines × 3 cells = 24 entries.
    for i: 0..7 {
        a := WIN_LINES[i * 3 + 0];
        b := WIN_LINES[i * 3 + 1];
        c := WIN_LINES[i * 3 + 2];

        if board.cells[a] == player &&
           board.cells[b] == player &&
           board.cells[c] == player {
            return true;
        }
    }
    return false;
}

// Returns true when no empty cell remains.
is_board_full :: (board: Board) -> bool {
    for cell: board.cells {
        if cell == EMPTY  return false;
    }
    return true;
}

// Apply a move. In Jai, *Board means "pointer to Board" — we pass by pointer
// so we can mutate the caller's data directly.
make_move :: (board: *Board, index: int, player: int) {
    board.cells[index] = player;
}

// Undo a move (used inside the recursive AI search).
undo_move :: (board: *Board, index: int) {
    board.cells[index] = EMPTY;
}

// -----------------------------------------------------------------------------
//  AI — Minimax with Alpha-Beta Pruning
// -----------------------------------------------------------------------------
//
//  The AI plays as PLAYER_O (score -1 is best for it).
//
//  Alpha-Beta pruning: we carry two bounds:
//    alpha = best score the maximiser (X) is guaranteed so far
//    beta  = best score the minimiser (O) is guaranteed so far
//  When beta <= alpha we can stop exploring — the opponent will never allow
//  this branch to be reached.
//
//  Multiple return values: Jai returns more than one value with  -> (T1, T2).

minimax :: (board: *Board, depth: int, is_maximising: bool, alpha: int, beta: int) -> int {
    // Terminal state checks — these are the base cases of the recursion.
    if check_winner(board.*, PLAYER_X)  return  10 - depth;   // X wins
    if check_winner(board.*, PLAYER_O)  return -10 + depth;   // O wins (AI)
    if is_board_full(board.*)           return  0;             // Draw

    // Use mutable copies of alpha/beta for this stack frame.
    a := alpha;
    b := beta;

    if is_maximising {
        best := -1000;
        for i: 0..BOARD_SIZE - 1 {
            if board.cells[i] != EMPTY  continue;

            make_move(board, i, PLAYER_X);
            score := minimax(board, depth + 1, false, a, b);
            undo_move(board, i);

            if score > best  best = score;
            if best > a      a    = best;
            if b <= a        break;   // Alpha-Beta cutoff
        }
        return best;
    } else {
        best := 1000;
        for i: 0..BOARD_SIZE - 1 {
            if board.cells[i] != EMPTY  continue;

            make_move(board, i, PLAYER_O);
            score := minimax(board, depth + 1, true, a, b);
            undo_move(board, i);

            if score < best  best = score;
            if best < b      b    = best;
            if b <= a        break;   // Alpha-Beta cutoff
        }
        return best;
    }
}

// Find the single best move for PLAYER_O and return its board index.
find_best_move :: (board: *Board) -> int {
    best_score := 1000;
    best_move  := -1;

    for i: 0..BOARD_SIZE - 1 {
        if board.cells[i] != EMPTY  continue;

        make_move(board, i, PLAYER_O);
        // Minimax starts at depth 0; human (maximiser) moves next.
        score := minimax(board, 0, true, -1000, 1000);
        undo_move(board, i);

        if score < best_score {
            best_score = score;
            best_move  = i;
        }
    }
    return best_move;
}

// -----------------------------------------------------------------------------
//  Input Helpers
// -----------------------------------------------------------------------------

// Read a single line from stdin and strip the trailing newline.
// Jai strings are NOT null-terminated; they carry explicit length.
read_line :: () -> string {
    builder: String_Builder;
    init_string_builder(*builder);
    defer free_buffers(*builder);   // 'defer' runs at scope close, like Go

    while true {
        ch: u8;
        bytes_read := read_from_standard_input(*ch, 1);
        if bytes_read <= 0       break;
        if ch == #char "\n"      break;
        if ch == #char "\r"      continue;
        append(*builder, ch);
    }
    return builder_to_string(*builder);
}

read_from_standard_input :: (ch: *u8, n: u64) -> int {
    #if OS == .WINDOWS { 
        stdin := GetStdHandle( STD_INPUT_HANDLE );
        bytes_read: s32 = 0;
        ReadConsoleA(stdin, ch, cast(s32)n, *bytes_read);
        return bytes_read;
    } else {
        bytes_read := read(STDIN_FILENO, ch, n);
        return bytes_read;
    }
}

// Parse a string as an integer. Returns (value, ok).
// Multiple return values are a first-class Jai feature.
parse_int :: (s: string) -> (int, bool) {
    if s.count == 0  return 0, false;

    result   := 0;
    negative := false;
    start    := 0;

    if s[0] == #char "-" {
        negative = true;
        start    = 1;
    }

    for i: start..s.count - 1 {
        ch := s[i];
        if ch < #char "0" || ch > #char "9"  return 0, false;
        result = result * 10 + (cast(int)(ch - #char "0"));
    }

    if negative  result = -result;
    return result, true;
}

// -----------------------------------------------------------------------------
//  Game Loop
// -----------------------------------------------------------------------------

main :: () {
    board: Board;   // Zero-initialised by default — all cells are EMPTY.

    print("=== Tic-Tac-Toe ===\n");
    print("You are X. AI is O.\n");
    print("Enter a number 1-9 matching the board position:\n");
    print(" 1 | 2 | 3\n---+---+---\n 4 | 5 | 6\n---+---+---\n 7 | 8 | 9\n\n");

    current_player := PLAYER_X;   // Human goes first.

    while true {
        print_board(board);

        if current_player == PLAYER_X {
            // ----- Human turn -----
            move := -1;
            while true {
                print("Your move (1-9): ");
                input := read_line();
                defer free(input);   // Free heap-allocated string when done.

                value, ok := parse_int(input);
                if !ok || value < 1 || value > 9 {
                    print("Invalid input. Enter a number between 1 and 9.\n");
                    continue;
                }

                idx := value - 1;   // Convert 1-based UI to 0-based index.
                if board.cells[idx] != EMPTY {
                    print("That cell is already taken. Try again.\n");
                    continue;
                }

                move = idx;
                break;
            }
            make_move(*board, move, PLAYER_X);

        } else {
            // ----- AI turn -----
            print("AI is thinking...\n");
            ai_move := find_best_move(*board);
            make_move(*board, ai_move, PLAYER_O);
            print("AI played at position %\n", ai_move + 1);
        }

        // Check game end conditions.
        if check_winner(board, current_player) {
            print_board(board);
            if current_player == PLAYER_X
                print("You win! Congratulations!\n");
            else
                print("AI wins! Better luck next time.\n");
            break;
        }

        if is_board_full(board) {
            print_board(board);
            print("It's a draw!\n");
            break;
        }

        // Flip player: multiplying by -1 toggles between PLAYER_X (1) and
        // PLAYER_O (-1). A neat trick using the signed encoding.
        current_player *= -1;
    }
}
```
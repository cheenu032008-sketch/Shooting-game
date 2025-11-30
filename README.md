# Shooting-game
made a game to python gui and pygame
import pygame
import chess
import sys
import random

# --- Constants and Colors ---
WIDTH, HEIGHT = 640, 640
BOARD_SIZE = WIDTH
SQ_SIZE = BOARD_SIZE // 8
FPS = 60

# Enhanced Colors
LIGHT_SQUARE = (235, 235, 208)
DARK_SQUARE = (119, 148, 85)
HIGHLIGHT_SELECT = (255, 255, 0, 150) # Semi-transparent yellow for selection
HIGHLIGHT_MOVE = (170, 255, 0, 100) # Semi-transparent green for valid moves
HIGHLIGHT_HINT = (255, 105, 180, 150) # Semi-transparent hot pink for hints

TEXT_COLOR_WHITE = (255, 255, 255)
TEXT_COLOR_BLACK = (0, 0, 0)
GAME_OVER_BG = (50, 50, 50)
GAME_OVER_TEXT = (255, 255, 255)

PIECE_FONT = None
UI_FONT = None

# --- AI Configuration ---
# Depth of the Minimax search for different difficulty levels
DIFFICULTY = {
    "Easy": 1,   # Looks 1 move ahead
    "Medium": 2, # Looks 2 moves ahead
    "Hard": 3    # Looks 3 moves ahead (Slower)
}

# Material piece values for AI evaluation
PIECE_VALUES = {
    chess.PAWN: 100,
    chess.KNIGHT: 320,
    chess.BISHOP: 330,
    chess.ROOK: 500,
    chess.QUEEN: 900,
    chess.KING: 20000 # King is worth a lot, but its movement is not usually part of material balance
}

# --- Initialization and Drawing Functions ---

def init_fonts():
    global PIECE_FONT, UI_FONT
    pygame.font.init()
    PIECE_FONT = pygame.font.SysFont('arial', 48, bold=True)
    UI_FONT = pygame.font.SysFont('arial', 24)

def draw_board(screen):
    """Draws the chessboard squares."""
    colors = [LIGHT_SQUARE, DARK_SQUARE]
    for r in range(8):
        for c in range(8):
            color = colors[(r + c) % 2]
            pygame.draw.rect(screen, color, pygame.Rect(c * SQ_SIZE, r * SQ_SIZE, SQ_SIZE, SQ_SIZE))

def draw_pieces(screen, board):
    """Draws the pieces (using text symbols)."""
    for r in range(8):
        for c in range(8):
            # The python-chess board is indexed a1 (0) to h8 (63)
            # Pygame draws top-down (row 0 is top of screen)
            # Chess ranks are bottom-up (rank 1 is bottom of board)
            square = chess.square(c, 7 - r)
            piece = board.piece_at(square)
            if piece:
                text = piece.symbol().upper() # White pieces uppercase
                if piece.color == chess.BLACK:
                    text = piece.symbol().lower() # Black pieces lowercase
                
                color = TEXT_COLOR_BLACK if piece.color == chess.WHITE else TEXT_COLOR_WHITE
                
                # Render piece with an outline for better visibility (GUI Enhancement)
                # Draw black text slightly offset to the side
                outline_color = TEXT_COLOR_WHITE if piece.color == chess.BLACK else TEXT_COLOR_BLACK
                outline_surface = PIECE_FONT.render(text, True, outline_color)
                
                center = (c * SQ_SIZE + SQ_SIZE // 2, r * SQ_SIZE + SQ_SIZE // 2)
                
                # Draw outline
                screen.blit(outline_surface, outline_surface.get_rect(center=(center[0]+1, center[1]+1)))
                screen.blit(outline_surface, outline_surface.get_rect(center=(center[0]-1, center[1]-1)))
                
                # Draw main piece color
                text_surface = PIECE_FONT.render(text, True, color)
                screen.blit(text_surface, text_surface.get_rect(center=center))

def highlight_squares(screen, selected_square, board, hint_move=None):
    """Highlights selected, valid move, and hint squares."""
    
    # 1. Highlight selected square
    if selected_square is not None:
        r, c = divmod(selected_square, 8)
        # Pygame Y-coordinate is (7 - r) * SQ_SIZE
        # Use a translucent rectangle (GUI Enhancement)
        s = pygame.Surface((SQ_SIZE, SQ_SIZE))
        s.set_alpha(150) # Transparency
        s.fill(HIGHLIGHT_SELECT[:-1]) # Use the color part of HIGHLIGHT_SELECT
        screen.blit(s, (c * SQ_SIZE, (7 - r) * SQ_SIZE))
        
        # 2. Highlight valid moves for the selected piece
        for move in board.legal_moves:
            if move.from_square == selected_square:
                to_r, to_c = divmod(move.to_square, 8)
                center = (to_c * SQ_SIZE + SQ_SIZE // 2, (7 - to_r) * SQ_SIZE + SQ_SIZE // 2)
                
                # Draw a dot or circle (GUI Enhancement)
                is_capture = board.piece_at(move.to_square) is not None
                
                if is_capture:
                    # Capture highlight (e.g., ring)
                    pygame.draw.circle(screen, HIGHLIGHT_MOVE[:-1], center, SQ_SIZE // 2 - 5, 4)
                else:
                    # Move dot
                    pygame.draw.circle(screen, HIGHLIGHT_MOVE[:-1], center, 10)

    # 3. Highlight the hint move
    if hint_move:
        from_r, from_c = divmod(hint_move.from_square, 8)
        to_r, to_c = divmod(hint_move.to_square, 8)

        # Highlight 'from' square of the hint
        s_from = pygame.Surface((SQ_SIZE, SQ_SIZE))
        s_from.set_alpha(150)
        s_from.fill(HIGHLIGHT_HINT[:-1])
        screen.blit(s_from, (from_c * SQ_SIZE, (7 - from_r) * SQ_SIZE))

        # Highlight 'to' square of the hint
        s_to = pygame.Surface((SQ_SIZE, SQ_SIZE))
        s_to.set_alpha(150)
        s_to.fill(HIGHLIGHT_HINT[:-1])
        screen.blit(s_to, (to_c * SQ_SIZE, (7 - to_r) * SQ_SIZE))


def draw_game_status(screen, board):
    """Displays check/checkmate/draw status and current turn (GUI Enhancement)."""
    status_text = ""
    if board.is_checkmate():
        winner = "Black" if board.turn == chess.WHITE else "White"
        status_text = f"CHECKMATE! {winner} Wins!"
    elif board.is_check():
        status_text = f"{'White' if board.turn == chess.WHITE else 'Black'} is in CHECK!"
    elif board.is_stalemate():
        status_text = "Draw by STALEMATE."
    elif board.is_insufficient_material():
        status_text = "Draw by Insufficient Material."
    elif board.is_seventyfive_moves():
        status_text = "Draw by 75-move rule."
    elif board.is_fivefold_repetition():
        status_text = "Draw by Fivefold Repetition."
    else:
        turn = "White" if board.turn == chess.WHITE else "Black"
        status_text = f"Turn: {turn}"

    # Draw a background bar at the top or bottom (GUI Enhancement)
    text_surface = UI_FONT.render(status_text, True, GAME_OVER_TEXT)
    rect = text_surface.get_rect(center=(WIDTH // 2, HEIGHT - 20)) # Place at the bottom
    
    # Draw a semi-transparent background for the status text
    bg_rect = rect.inflate(10, 5)
    pygame.draw.rect(screen, GAME_OVER_BG, bg_rect, border_radius=5)
    screen.blit(text_surface, rect)


# --- AI Engine (Minimax with Alpha-Beta Pruning) ---

def evaluate_board(board):
    """Simple material-based evaluation. Positive is good for White, negative for Black."""
    if board.is_checkmate():
        # Checkmate is the highest/lowest score possible
        return -float('inf') if board.turn == chess.WHITE else float('inf')
    if board.is_stalemate() or board.is_insufficient_material() or board.is_repetition():
        return 0

    score = 0
    for square in chess.SQUARES:
        piece = board.piece_at(square)
        if piece:
            value = PIECE_VALUES.get(piece.piece_type, 0)
            if piece.color == chess.WHITE:
                score += value
            else:
                score -= value
    
    # Simple additional bonus for mobility/center control could be added here
    return score

def minimax_alpha_beta(board, depth, alpha, beta, maximizing_player):
    """Minimax search with alpha-beta pruning."""
    if depth == 0 or board.is_game_over():
        return evaluate_board(board)

    if maximizing_player:
        max_eval = -float('inf')
        # Sort moves for better pruning (optional, but good practice)
        moves = sorted(list(board.legal_moves), key=lambda move: move_value(board, move), reverse=True)
        for move in moves:
            board.push(move)
            eval = minimax_alpha_beta(board, depth - 1, alpha, beta, False)
            board.pop()
            max_eval = max(max_eval, eval)
            alpha = max(alpha, eval)
            if beta <= alpha:
                break
        return max_eval
    else:
        min_eval = float('inf')
        moves = sorted(list(board.legal_moves), key=lambda move: move_value(board, move))
        for move in moves:
            board.push(move)
            eval = minimax_alpha_beta(board, depth - 1, alpha, beta, True)
            board.pop()
            min_eval = min(min_eval, eval)
            beta = min(beta, eval)
            if beta <= alpha:
                break
        return min_eval

def move_value(board, move):
    """Estimate the value of a move for move ordering (basic: look for captures)."""
    # Simple check for capture
    target_piece = board.piece_at(move.to_square)
    if target_piece:
        return PIECE_VALUES.get(target_piece.piece_type, 0)
    return 0

def find_best_move(board, depth):
    """Iterates through legal moves to find the one with the best minimax score."""
    best_move = None
    if board.turn == chess.WHITE:
        max_eval = -float('inf')
        # White is maximizing player
        moves = sorted(list(board.legal_moves), key=lambda move: move_value(board, move), reverse=True)
        for move in moves:
            board.push(move)
            eval = minimax_alpha_beta(board, depth - 1, -float('inf'), float('inf'), False)
            board.pop()
            if eval > max_eval:
                max_eval = eval
                best_move = move
    else:
        min_eval = float('inf')
        # Black is minimizing player
        moves = sorted(list(board.legal_moves), key=lambda move: move_value(board, move))
        for move in moves:
            board.push(move)
            eval = minimax_alpha_beta(board, depth - 1, -float('inf'), float('inf'), True)
            board.pop()
            if eval < min_eval:
                min_eval = eval
                best_move = move
                
    return best_move

def get_hint_move(board):
    """Provides a 'hint' by calculating the best move at a reduced depth (e.g., depth 1)."""
    # To make it slightly less predictable, we can search at depth 1 (Easy)
    # The hint may not be the *best* move, but a *good* one.
    return find_best_move(board, 1)

# --- Main Game Loop ---

def main():
    pygame.init()
    screen = pygame.display.set_mode((WIDTH, HEIGHT))
    pygame.display.set_caption('Python Chess (Enhanced)')
    clock = pygame.time.Clock()
    board = chess.Board()
    init_fonts()

    # --- Game Modes and AI Settings (New) ---
    # Options: "HvsH" (Human vs Human), "HvsA" (Human vs AI)
    game_mode = "HvsA" 
    ai_color = chess.BLACK
    ai_depth = DIFFICULTY["Medium"] # Set default difficulty
    
    # Game State Variables
    selected_square = None
    hint_move = None # Stores the calculated hint move
    show_hint = False # Flag to display hint
    running = True

    while running:
        is_ai_turn = game_mode == "HvsA" and board.turn == ai_color
        
        # --- Handle Events ---
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            
            # Key Press Events (GUI Enhancement - Hint)
            elif event.type == pygame.KEYDOWN:
                # Toggle hint on 'h' key press
                if event.key == pygame.K_h:
                    show_hint = not show_hint
                    if show_hint:
                        # Calculate hint only when needed
                        hint_move = get_hint_move(board)
                    else:
                        hint_move = None
                # Undo move on 'z' key press
                elif event.key == pygame.K_z:
                    if len(board.move_stack) > 0:
                        board.pop()
                        # If in HvsA mode, undo two moves (Player + AI)
                        if game_mode == "HvsA" and len(board.move_stack) > 0:
                             board.pop()
                        selected_square = None # Clear selection on undo
                        hint_move = None # Clear hint on undo
                        show_hint = False
                        
            # Mouse Click Events (Human Player)
            elif event.type == pygame.MOUSEBUTTONDOWN and not board.is_game_over() and not is_ai_turn:
                x, y = event.pos
                c, r = x // SQ_SIZE, 7 - (y // SQ_SIZE)
                square = chess.square(c, r)
                
                piece = board.piece_at(square)
                
                if selected_square is None:
                    # 1. Select a piece
                    if piece and piece.color == board.turn:
                        selected_square = square
                else:
                    # 2. Make a move
                    move = chess.Move(selected_square, square)
                    
                    # Handle promotion - Default to Queen for simplicity
                    if piece and piece.piece_type == chess.PAWN and (square >= chess.square(0, 7) or square <= chess.square(7, 0)):
                        move = chess.Move(selected_square, square, promotion=chess.QUEEN)

                    if move in board.legal_moves:
                        board.push(move)
                        selected_square = None
                        hint_move = None # Clear hint after a move
                        show_hint = False
                    else:
                        # If clicking on another piece of the same color, re-select
                        if piece and piece.color == board.turn:
                            selected_square = square
                        else:
                            # Deselect if it's an illegal move or clicking empty square
                            selected_square = None

        # --- AI Move Execution ---
        if is_ai_turn and not board.is_game_over():
            # A small delay for user experience
            pygame.time.wait(500) 
            
            # Find the best move based on current difficulty
            ai_move = find_best_move(board, ai_depth)
            
            if ai_move:
                board.push(ai_move)
            
            # Clear hint after AI moves
            hint_move = None 
            show_hint = False

        # --- Drawing Loop ---
        draw_board(screen)
        
        # Pass hint_move to highlight function if we are showing the hint
        if show_hint:
            highlight_squares(screen, selected_square, board, hint_move)
        else:
            highlight_squares(screen, selected_square, board)
            
        draw_pieces(screen, board)
        draw_game_status(screen, board)

        pygame.display.flip()
        clock.tick(FPS)

    pygame.quit()
    sys.exit()

if __name__ == '__main__':
    main()

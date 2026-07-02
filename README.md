<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="TicTacFlow — A sleek tic-tac-toe game. Play vs a friend or challenge an unbeatable AI powered by the minimax algorithm." />
  <title>TicTacFlow — Tic-Tac-Toe · SkillCraft Task 04</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <div class="app-bg">
    <div class="bg-orb bg-orb-1"></div>
    <div class="bg-orb bg-orb-2"></div>
  </div>

  <main class="app-shell">

    <!-- Header -->
    <header class="app-header">
      <div class="brand">
        <span class="brand-icon">✕ ○</span>
        <h1 class="brand-title">TicTacFlow</h1>
      </div>
      <p class="brand-sub">Tic-Tac-Toe · Reimagined</p>
    </header>

    <!-- Mode Selector -->
    <div class="mode-selector" id="mode-selector" role="group" aria-label="Game mode">
      <button class="mode-btn active" id="mode-btn-pvp" aria-pressed="true">
        <span class="mode-icon">👥</span>
        <span>2 Players</span>
      </button>
      <button class="mode-btn" id="mode-btn-pvc" aria-pressed="false">
        <span class="mode-icon">🤖</span>
        <span>vs Computer</span>
      </button>
    </div>

    <!-- Difficulty selector (only for PvC) -->
    <div class="difficulty-row" id="difficulty-row" hidden>
      <span class="diff-label">Difficulty:</span>
      <div class="diff-btns" role="group" aria-label="AI difficulty">
        <button class="diff-btn" id="diff-easy"   aria-pressed="false">Easy</button>
        <button class="diff-btn active" id="diff-hard" aria-pressed="true">Unbeatable</button>
      </div>
    </div>

    <!-- Status bar -->
    <div class="status-bar" id="status-bar" aria-live="polite">
      <div class="status-icon" id="status-icon" aria-hidden="true"></div>
      <div class="status-text" id="status-text">Player X's turn</div>
    </div>

    <!-- Board -->
    <div class="board-wrap">
      <div class="board" id="board" role="grid" aria-label="Tic-tac-toe game board">
        <!-- 9 cells injected by JS -->
      </div>
      <!-- Win line overlay -->
      <svg class="win-line-svg" id="win-line-svg" viewBox="0 0 3 3" fill="none" aria-hidden="true">
        <line class="win-line" id="win-line" x1="0" y1="0" x2="0" y2="0" />
      </svg>
    </div>

    <!-- Scoreboard -->
    <div class="scoreboard" aria-label="Scoreboard">
      <div class="score-block" id="score-x-block">
        <div class="score-symbol x-sym">✕</div>
        <div class="score-label" id="score-x-label">Player X</div>
        <div class="score-value" id="score-x">0</div>
      </div>
      <div class="score-block score-draws">
        <div class="score-symbol draw-sym">—</div>
        <div class="score-label">Draws</div>
        <div class="score-value" id="score-draw">0</div>
      </div>
      <div class="score-block" id="score-o-block">
        <div class="score-symbol o-sym">○</div>
        <div class="score-label" id="score-o-label">Player O</div>
        <div class="score-value" id="score-o">0</div>
      </div>
    </div>

    <!-- Actions -->
    <div class="actions-row">
      <button class="btn-action btn-reset" id="btn-reset" aria-label="Reset current game">
        ↺ New Game
      </button>
      <button class="btn-action btn-clear" id="btn-clear-scores" aria-label="Clear all scores">
        🗑 Clear Scores
      </button>
    </div>

  </main>

  <!-- Win/Draw Modal -->
  <div class="modal-overlay" id="modal-overlay" hidden aria-modal="true" role="dialog" aria-labelledby="modal-title">
    <div class="modal-card" id="modal-card">
      <div class="modal-emoji" id="modal-emoji" aria-hidden="true"></div>
      <h2 class="modal-title" id="modal-title"></h2>
      <p class="modal-sub" id="modal-sub"></p>
      <div class="modal-actions">
        <button class="btn-modal-primary" id="modal-play-again" aria-label="Play again">
          Play Again
        </button>
        <button class="btn-modal-secondary" id="modal-close" aria-label="Close result dialog">
          Close
        </button>
      </div>
    </div>
  </div>

  <script src="app.js"></script>
</body>
</html>

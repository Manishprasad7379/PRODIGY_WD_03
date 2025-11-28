<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Tic-Tac-Toe</title>
    <style>
      :root {
        color-scheme: light dark;
        font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
      }

      body {
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        margin: 0;
        background: radial-gradient(circle, #2b5876, #4e4376);
        color: #fff;
      }

      .app {
        width: min(90vw, 420px);
        background: rgba(0, 0, 0, 0.35);
        border-radius: 20px;
        padding: 32px 28px 40px;
        box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
        text-align: center;
      }

      h1 {
        margin-top: 0;
        letter-spacing: 0.1em;
      }

      .status {
        font-size: 1.15rem;
        margin: 0 0 18px;
      }

      .board {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 12px;
        margin-bottom: 22px;
      }

      button.cell {
        width: 100%;
        aspect-ratio: 1 / 1;
        border: 2px solid rgba(255, 255, 255, 0.55);
        background: rgba(255, 255, 255, 0.08);
        border-radius: 16px;
        color: #fff;
        font-size: 2.5rem;
        font-weight: 600;
        cursor: pointer;
        transition: transform 0.15s ease, background 0.2s ease;
      }

      button.cell:hover:enabled {
        background: rgba(255, 255, 255, 0.2);
        transform: translateY(-4px);
      }

      button.cell:disabled {
        cursor: not-allowed;
      }

      .actions {
        display: flex;
        gap: 12px;
        justify-content: center;
      }

      .actions button {
        padding: 10px 20px;
        border-radius: 999px;
        border: none;
        text-transform: uppercase;
        background: #ffcc00;
        color: #222;
        font-weight: 600;
        cursor: pointer;
        transition: transform 0.2s ease, box-shadow 0.2s ease;
      }

      .actions button:hover {
        transform: translateY(-2px);
        box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
      }

      .highlight {
        background: rgba(255, 255, 255, 0.35) !important;
        color: #222;
      }
    </style>
  </head>
  <body>
    <div class="app">
      <h1>Tic-Tac-Toe</h1>
      <p class="status" id="status">Player X goes first</p>
      <div class="board" id="board"></div>
      <div class="actions">
        <button id="reset">New Game</button>
      </div>
    </div>

    <script>
      const boardElement = document.getElementById("board");
      const statusElement = document.getElementById("status");
      const resetButton = document.getElementById("reset");

      const winningCombos = [
        [0, 1, 2],
        [3, 4, 5],
        [6, 7, 8],
        [0, 3, 6],
        [1, 4, 7],
        [2, 5, 8],
        [0, 4, 8],
        [2, 4, 6],
      ];

      let boardState = Array(9).fill(null);
      let currentPlayer = "X";
      let gameOver = false;

      function initBoard() {
        boardElement.innerHTML = "";
        boardState.forEach((value, index) => {
          const cell = document.createElement("button");
          cell.className = "cell";
          cell.dataset.index = index;
          cell.textContent = value ?? "";
          cell.addEventListener("click", handleCellClick);
          boardElement.appendChild(cell);
        });
      }

      function handleCellClick(event) {
        const { index } = event.target.dataset;
        if (gameOver || boardState[index]) return;

        boardState[index] = currentPlayer;
        event.target.textContent = currentPlayer;
        event.target.disabled = true;

        if (checkWinner()) {
          statusElement.textContent = `Player ${currentPlayer} wins!`;
          gameOver = true;
          return;
        }

        if (boardState.every(Boolean)) {
          statusElement.textContent = "It's a draw!";
          gameOver = true;
          return;
        }

        currentPlayer = currentPlayer === "X" ? "O" : "X";
        statusElement.textContent = `Player ${currentPlayer}'s turn`;
      }

      function checkWinner() {
        for (const combo of winningCombos) {
          const [a, b, c] = combo;
          if (
            boardState[a] &&
            boardState[a] === boardState[b] &&
            boardState[a] === boardState[c]
          ) {
            highlightCells(combo);
            return true;
          }
        }
        return false;
      }

      function highlightCells(combo) {
        combo.forEach((index) => {
          const cell = boardElement.querySelector(`[data-index="${index}"]`);
          cell.classList.add("highlight");
        });
      }

      function resetGame() {
        boardState = Array(9).fill(null);
        currentPlayer = "X";
        gameOver = false;
        statusElement.textContent = "Player X goes first";
        initBoard();
      }

      resetButton.addEventListener("click", resetGame);
      initBoard();
    </script>
  </body>
</html>

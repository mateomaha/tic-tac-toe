<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tic Tac Toe - vs Computer</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #f5f5f5;
      font-family: Arial, sans-serif;
    }
    .container {
      text-align: center;
    }
    h1 {
      margin-bottom: 20px;
    }
    .board {
      display: grid;
      grid-template-columns: repeat(3, 100px);
      grid-template-rows: repeat(3, 100px);
      gap: 5px;
    }
    .cell {
      width: 100px;
      height: 100px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 2.5rem;
      font-weight: bold;
      background: #fff;
      border: 2px solid #333;
      cursor: pointer;
    }
    .cell.taken {
      cursor: not-allowed;
      color: #444;
    }
    .status {
      margin: 20px 0;
      font-size: 1.2rem;
    }
    button {
      padding: 10px 20px;
      font-size: 1rem;
      border: none;
      background: #333;
      color: #fff;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background: #555;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Tic Tac Toe (vs Computer)</h1>
    <div class="board" id="board"></div>
    <p class="status" id="status">Your turn (X)</p>
    <button onclick="resetGame()">Restart</button>
  </div>

  <script>
    const board = document.getElementById("board");
    const statusText = document.getElementById("status");
    let gameActive = true;
    let gameState = ["", "", "", "", "", "", "", "", ""];
    let human = "X";
    let computer = "O";

    const winCombos = [
      [0,1,2], [3,4,5], [6,7,8],
      [0,3,6], [1,4,7], [2,5,8],
      [0,4,8], [2,4,6]
    ];

    function createBoard() {
      board.innerHTML = "";
      gameState = ["", "", "", "", "", "", "", "", ""];
      gameActive = true;
      statusText.textContent = "Your turn (X)";
      for (let i = 0; i < 9; i++) {
        const cell = document.createElement("div");
        cell.classList.add("cell");
        cell.dataset.index = i;
        cell.addEventListener("click", handleCellClick);
        board.appendChild(cell);
      }
    }

    function handleCellClick(e) {
      const index = e.target.dataset.index;
      if (gameState[index] !== "" || !gameActive) return;

      makeMove(index, human);

      if (gameActive) {
        setTimeout(computerMove, 500);
      }
    }

    function makeMove(index, player) {
      gameState[index] = player;
      const cell = board.querySelector([data-index='${index}']);
      cell.textContent = player;
      cell.classList.add("taken");

      checkResult(player);
    }

    function checkResult(player) {
      let roundWon = false;
      for (let combo of winCombos) {
        const [a, b, c] = combo;
        if (gameState[a] && gameState[a] === gameState[b] && gameState[a] === gameState[c]) {
          roundWon = true;
          break;
        }
      }

      if (roundWon) {
        statusText.textContent = ${player === human ? "You win 🎉" : "Computer wins 🤖"};
        gameActive = false;
        return;
      }

      if (!gameState.includes("")) {
        statusText.textContent = "It's a Draw 🤝";
        gameActive = false;
        return;
      }

      if (player === human) {
        statusText.textContent = "Computer's turn (O)";
      } else {
        statusText.textContent = "Your turn (X)";
      }
    }

    function computerMove() {
      // Try to win or block
      let bestMove = findBestMove();
      if (bestMove === null) {
        // Pick random empty cell
        const available = gameState.map((v, i) => v === "" ? i : null).filter(v => v !== null);
        bestMove = available[Math.floor(Math.random() * available.length)];
      }
      makeMove(bestMove, computer);
    }

    function findBestMove() {
      // First check if computer can win
      for (let combo of winCombos) {
        const [a, b, c] = combo;
        let values = [gameState[a], gameState[b], gameState[c]];
        if (values.filter(v => v === computer).length === 2 && values.includes("")) {
          return combo[values.indexOf("")];
        }
      }
      // Then block human
      for (let combo of winCombos) {
        const [a, b, c] = combo;
        let values = [gameState[a], gameState[b], gameState[c]];
        if (values.filter(v => v === human).length === 2 && values.includes("")) {
          return combo[values.indexOf("")];
        }
      }
      return null;
    }

    function resetGame() {
      createBoard();
    }

    createBoard();
  </script>
</body>
</html>

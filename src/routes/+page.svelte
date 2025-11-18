<script lang="ts">
	// Game state: each cell can be 'X', 'O', or empty string
	let board: string[] = $state(['', '', '', '', '', '', '', '', '']);
	let currentPlayer: 'X' | 'O' = $state('X');
	let winner: string | null = $state(null);
	let isDraw: boolean = $state(false);
	let gameMode: 'pvp' | 'cpu' = $state('pvp');
	let cpuThinking: boolean = $state(false);

	// All possible winning combinations
	const winPatterns = [
		[0, 1, 2], [3, 4, 5], [6, 7, 8], // rows
		[0, 3, 6], [1, 4, 7], [2, 5, 8], // columns
		[0, 4, 8], [2, 4, 6]              // diagonals
	];

	// Handle when a cell is clicked
	function handleClick(index: number) {
		// Don't allow click if game is over or cell is already filled
		if (winner || isDraw || board[index] !== '' || cpuThinking) return;

		// In CPU mode, only allow human (X) to click
		if (gameMode === 'cpu' && currentPlayer !== 'X') return;

		// Place the current player's mark
		board[index] = currentPlayer;

		// Check if current player won
		if (checkWinner()) {
			winner = currentPlayer;
			return;
		}

		// Check if board is full (draw)
		if (board.every(cell => cell !== '')) {
			isDraw = true;
			return;
		}

		// Switch to the other player
		currentPlayer = currentPlayer === 'X' ? 'O' : 'X';

		// If CPU mode and now CPU's turn, make CPU move
		if (gameMode === 'cpu' && currentPlayer === 'O' && !winner && !isDraw) {
			cpuThinking = true;
			setTimeout(makeCpuMove, 500);
		}
	}

	// CPU makes a move using minimax algorithm
	function makeCpuMove() {
		const bestMove = getBestMove();
		if (bestMove !== -1) {
			board[bestMove] = 'O';

			if (checkWinner()) {
				winner = 'O';
			} else if (board.every(cell => cell !== '')) {
				isDraw = true;
			} else {
				currentPlayer = 'X';
			}
		}
		cpuThinking = false;
	}

	// Minimax algorithm to find the best move
	function minimax(testBoard: string[], depth: number, isMaximizing: boolean): number {
		// Check for terminal states
		const result = evaluateBoard(testBoard);
		if (result !== null) return result;

		if (isMaximizing) {
			let bestScore = -Infinity;
			for (let i = 0; i < 9; i++) {
				if (testBoard[i] === '') {
					testBoard[i] = 'O';
					const score = minimax(testBoard, depth + 1, false);
					testBoard[i] = '';
					bestScore = Math.max(score, bestScore);
				}
			}
			return bestScore;
		} else {
			let bestScore = Infinity;
			for (let i = 0; i < 9; i++) {
				if (testBoard[i] === '') {
					testBoard[i] = 'X';
					const score = minimax(testBoard, depth + 1, true);
					testBoard[i] = '';
					bestScore = Math.min(score, bestScore);
				}
			}
			return bestScore;
		}
	}

	// Evaluate the board state
	function evaluateBoard(testBoard: string[]): number | null {
		for (const pattern of winPatterns) {
			const [a, b, c] = pattern;
			if (testBoard[a] !== '' && testBoard[a] === testBoard[b] && testBoard[a] === testBoard[c]) {
				return testBoard[a] === 'O' ? 10 : -10;
			}
		}
		if (testBoard.every(cell => cell !== '')) return 0;
		return null;
	}

	// Find the best move for CPU
	function getBestMove(): number {
		let bestScore = -Infinity;
		let bestMove = -1;

		for (let i = 0; i < 9; i++) {
			if (board[i] === '') {
				board[i] = 'O';
				const score = minimax([...board], 0, false);
				board[i] = '';

				if (score > bestScore) {
					bestScore = score;
					bestMove = i;
				}
			}
		}

		return bestMove;
	}

	// Check if there's a winner
	function checkWinner(): boolean {
		return winPatterns.some(pattern => {
			const [a, b, c] = pattern;
			return board[a] !== '' && 
			       board[a] === board[b] && 
			       board[a] === board[c];
		});
	}

	// Reset the game
	function resetGame() {
		board = ['', '', '', '', '', '', '', '', ''];
		currentPlayer = 'X';
		winner = null;
		isDraw = false;
		cpuThinking = false;
	}

	// Switch game mode
	function setGameMode(mode: 'pvp' | 'cpu') {
		gameMode = mode;
		resetGame();
	}
</script>

<div class="container">
	<h1>Tic Tac Toe</h1>
	
	<div class="mode-selector">
		<button 
			class="mode-btn" 
			class:active={gameMode === 'pvp'}
			onclick={() => setGameMode('pvp')}
		>
			👥 Player vs Player
		</button>
		<button 
			class="mode-btn" 
			class:active={gameMode === 'cpu'}
			onclick={() => setGameMode('cpu')}
		>
			🤖 Player vs CPU
		</button>
	</div>

	<div class="status">
		{#if winner}
			<p class="winner">🎉 {gameMode === 'cpu' && winner === 'O' ? 'CPU' : `Player ${winner}`} wins!</p>
		{:else if isDraw}
			<p class="draw">It's a draw!</p>
		{:else if cpuThinking}
			<p>CPU is thinking...</p>
		{:else}
			<p>Current player: <span class="player-{currentPlayer}">{gameMode === 'cpu' && currentPlayer === 'O' ? 'CPU (O)' : currentPlayer}</span></p>
		{/if}
	</div>

	<div class="board">
		{#each board as cell, index}
			<button 
				class="cell" 
				class:x={cell === 'X'}
				class:o={cell === 'O'}
				onclick={() => handleClick(index)}
			>
				{cell}
			</button>
		{/each}
	</div>

	<button class="reset-btn" onclick={resetGame}>Reset Game</button>
</div>

<style>
	.container {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		min-height: 100vh;
		font-family: 'Arial', sans-serif;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		padding: 20px;
	}

	h1 {
		font-size: 3rem;
		margin-bottom: 20px;
		text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
	}

	.status {
		font-size: 1.5rem;
		margin-bottom: 20px;
		min-height: 40px;
	}

	.mode-selector {
		display: flex;
		gap: 15px;
		margin-bottom: 25px;
	}

	.mode-btn {
		padding: 12px 24px;
		font-size: 1rem;
		font-weight: bold;
		background: rgba(255, 255, 255, 0.2);
		color: white;
		border: 2px solid rgba(255, 255, 255, 0.3);
		border-radius: 25px;
		cursor: pointer;
		transition: all 0.3s ease;
	}

	.mode-btn:hover {
		background: rgba(255, 255, 255, 0.3);
		transform: translateY(-2px);
	}

	.mode-btn.active {
		background: white;
		color: #667eea;
		border-color: white;
	}

	.winner {
		color: #ffd700;
		font-weight: bold;
		animation: bounce 0.5s ease infinite alternate;
	}

	.draw {
		color: #ffeb3b;
		font-weight: bold;
	}

	.player-X {
		color: #ff6b6b;
		font-weight: bold;
	}

	.player-O {
		color: #4ecdc4;
		font-weight: bold;
	}

	.board {
		display: grid;
		grid-template-columns: repeat(3, 120px);
		grid-template-rows: repeat(3, 120px);
		gap: 10px;
		margin-bottom: 30px;
		background: rgba(255, 255, 255, 0.1);
		padding: 10px;
		border-radius: 10px;
		box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
	}

	.cell {
		width: 120px;
		height: 120px;
		font-size: 3rem;
		font-weight: bold;
		background: white;
		border: none;
		border-radius: 10px;
		cursor: pointer;
		transition: all 0.3s ease;
		box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
	}

	.cell:hover:not(.x):not(.o) {
		background: #f0f0f0;
		transform: scale(1.05);
	}

	.cell:active {
		transform: scale(0.95);
	}

	.cell.x {
		color: #ff6b6b;
		cursor: not-allowed;
	}

	.cell.o {
		color: #4ecdc4;
		cursor: not-allowed;
	}

	.reset-btn {
		padding: 15px 40px;
		font-size: 1.2rem;
		font-weight: bold;
		background: #ffd700;
		color: #333;
		border: none;
		border-radius: 50px;
		cursor: pointer;
		transition: all 0.3s ease;
		box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
	}

	.reset-btn:hover {
		background: #ffed4e;
		transform: translateY(-2px);
		box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
	}

	.reset-btn:active {
		transform: translateY(0);
	}

	@keyframes bounce {
		from {
			transform: translateY(0);
		}
		to {
			transform: translateY(-10px);
		}
	}

	@media (max-width: 600px) {
		h1 {
			font-size: 2rem;
		}

		.board {
			grid-template-columns: repeat(3, 90px);
			grid-template-rows: repeat(3, 90px);
			gap: 8px;
		}

		.cell {
			width: 90px;
			height: 90px;
			font-size: 2.5rem;
		}
	}
</style>

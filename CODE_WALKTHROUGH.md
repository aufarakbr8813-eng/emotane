# 🎓 Code Walkthrough - Line by Line

This document explains the game code with inline comments. Use this alongside the main README.md!

## The Complete Game Code Explained

```svelte
<!-- 
  SCRIPT SECTION: The Brain of Our Game
  This is where all the logic happens!
-->
<script lang="ts">
	// 🎮 GAME STATE - These variables track the game's current situation
	
	// The board: an array of 9 cells (positions 0-8)
	// Each cell can be 'X', 'O', or empty ''
	let board: string[] = $state(['', '', '', '', '', '', '', '', '']);
	
	// Whose turn is it? 'X' or 'O'
	let currentPlayer: 'X' | 'O' = $state('X');
	
	// Did someone win? null means no winner yet
	let winner: string | null = $state(null);
	
	// Is the game a draw (tie)? true or false
	let isDraw: boolean = $state(false);

	// 🏆 WIN PATTERNS - All the ways to win
	// These are the positions that need to match for a win
	const winPatterns = [
		[0, 1, 2], // Top row
		[3, 4, 5], // Middle row
		[6, 7, 8], // Bottom row
		[0, 3, 6], // Left column
		[1, 4, 7], // Middle column
		[2, 5, 8], // Right column
		[0, 4, 8], // Diagonal top-left to bottom-right
		[2, 4, 6]  // Diagonal top-right to bottom-left
	];

	// 🖱️ HANDLE CLICK - What happens when you click a cell
	function handleClick(index: number) {
		// STEP 1: Check if the move is allowed
		// Don't allow click if:
		// - There's already a winner
		// - The game is a draw
		// - The cell is already filled
		if (winner || isDraw || board[index] !== '') return;

		// STEP 2: Place the player's mark in the cell
		board[index] = currentPlayer;

		// STEP 3: Check if this move created a win
		if (checkWinner()) {
			winner = currentPlayer; // We have a winner!
			return; // Stop here, game is over
		}

		// STEP 4: Check if the board is full (all cells have X or O)
		// .every() checks if EVERY cell is not empty
		if (board.every(cell => cell !== '')) {
			isDraw = true; // It's a tie!
			return; // Stop here, game is over
		}

		// STEP 5: Switch to the other player
		// If it was X's turn, make it O's turn (and vice versa)
		// The ? : is called a "ternary operator" - it's a short if-else
		currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
	}

	// 🔍 CHECK WINNER - Look for three in a row
	function checkWinner(): boolean {
		// .some() returns true if ANY pattern is a win
		return winPatterns.some(pattern => {
			// Break the pattern into three positions
			// Example: [0, 1, 2] becomes a=0, b=1, c=2
			const [a, b, c] = pattern;
			
			// Check if all three positions:
			// 1. Are not empty (board[a] !== '')
			// 2. All match each other (a === b === c)
			return board[a] !== '' && 
			       board[a] === board[b] && 
			       board[a] === board[c];
		});
	}

	// 🔄 RESET GAME - Start a new game
	function resetGame() {
		board = ['', '', '', '', '', '', '', '', '']; // Clear the board
		currentPlayer = 'X';  // X goes first again
		winner = null;        // No winner yet
		isDraw = false;       // Not a draw
	}
</script>

<!-- 
  HTML/TEMPLATE SECTION: What You See on Screen
  This defines the structure of our page
-->
<div class="container">
	<!-- Game Title -->
	<h1>Tic Tac Toe</h1>
	
	<!-- Status Display - Shows different messages based on game state -->
	<div class="status">
		<!-- If there's a winner, show this -->
		{#if winner}
			<p class="winner">🎉 Player {winner} wins!</p>
		
		<!-- Otherwise, if it's a draw, show this -->
		{:else if isDraw}
			<p class="draw">It's a draw!</p>
		
		<!-- Otherwise (game is still going), show whose turn it is -->
		{:else}
			<p>Current player: <span class="player-{currentPlayer}">{currentPlayer}</span></p>
		{/if}
	</div>

	<!-- The Game Board - 9 cells in a 3x3 grid -->
	<div class="board">
		<!-- Loop through each cell in the board -->
		<!-- 'cell' is the value ('X', 'O', or '') -->
		<!-- 'index' is the position (0-8) -->
		{#each board as cell, index}
			<button 
				class="cell"
				class:x={cell === 'X'}     <!-- Add 'x' class if cell has X -->
				class:o={cell === 'O'}     <!-- Add 'o' class if cell has O -->
				onclick={() => handleClick(index)}  <!-- Click handler -->
			>
				{cell}  <!-- Show X, O, or nothing -->
			</button>
		{/each}
	</div>

	<!-- Reset Button -->
	<button class="reset-btn" onclick={resetGame}>Reset Game</button>
</div>

<!-- 
  STYLE SECTION: How Things Look
  This is CSS that makes the game pretty!
-->
<style>
	/* Main container - centers everything on the page */
	.container {
		display: flex;              /* Use flexbox for layout */
		flex-direction: column;     /* Stack items vertically */
		align-items: center;        /* Center horizontally */
		justify-content: center;    /* Center vertically */
		min-height: 100vh;          /* Full screen height */
		font-family: 'Arial', sans-serif;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		padding: 20px;
	}

	/* Game title */
	h1 {
		font-size: 3rem;            /* Big text */
		margin-bottom: 20px;
		text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3); /* Shadow effect */
	}

	/* Status display area */
	.status {
		font-size: 1.5rem;
		margin-bottom: 20px;
		min-height: 40px;           /* Reserve space so text doesn't jump */
	}

	/* Winner message - gold and bouncy! */
	.winner {
		color: #ffd700;             /* Gold color */
		font-weight: bold;
		animation: bounce 0.5s ease infinite alternate; /* Bouncing animation */
	}

	/* Draw message */
	.draw {
		color: #ffeb3b;             /* Yellow color */
		font-weight: bold;
	}

	/* Player X color */
	.player-X {
		color: #ff6b6b;             /* Red-ish */
		font-weight: bold;
	}

	/* Player O color */
	.player-O {
		color: #4ecdc4;             /* Teal */
		font-weight: bold;
	}

	/* The game board - 3x3 grid */
	.board {
		display: grid;                          /* Use CSS Grid */
		grid-template-columns: repeat(3, 120px); /* 3 columns, 120px each */
		grid-template-rows: repeat(3, 120px);    /* 3 rows, 120px each */
		gap: 10px;                              /* Space between cells */
		margin-bottom: 30px;
		background: rgba(255, 255, 255, 0.1);   /* Semi-transparent white */
		padding: 10px;
		border-radius: 10px;                    /* Rounded corners */
		box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3); /* Shadow effect */
	}

	/* Each cell button */
	.cell {
		width: 120px;
		height: 120px;
		font-size: 3rem;            /* Big X and O */
		font-weight: bold;
		background: white;
		border: none;
		border-radius: 10px;
		cursor: pointer;            /* Show hand cursor on hover */
		transition: all 0.3s ease;  /* Smooth transitions */
		box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
	}

	/* Hover effect on empty cells */
	.cell:hover:not(.x):not(.o) {
		background: #f0f0f0;        /* Slightly gray */
		transform: scale(1.05);     /* Grow slightly */
	}

	/* Click effect on all cells */
	.cell:active {
		transform: scale(0.95);     /* Shrink slightly */
	}

	/* Cell with X */
	.cell.x {
		color: #ff6b6b;             /* Red color for X */
		cursor: not-allowed;        /* Show "no" cursor (can't click again) */
	}

	/* Cell with O */
	.cell.o {
		color: #4ecdc4;             /* Teal color for O */
		cursor: not-allowed;        /* Show "no" cursor */
	}

	/* Reset button */
	.reset-btn {
		padding: 15px 40px;
		font-size: 1.2rem;
		font-weight: bold;
		background: #ffd700;        /* Gold background */
		color: #333;                /* Dark text */
		border: none;
		border-radius: 50px;        /* Very rounded (pill shape) */
		cursor: pointer;
		transition: all 0.3s ease;
		box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
	}

	/* Reset button hover effect */
	.reset-btn:hover {
		background: #ffed4e;        /* Brighter gold */
		transform: translateY(-2px); /* Move up slightly */
		box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3); /* Bigger shadow */
	}

	/* Reset button click effect */
	.reset-btn:active {
		transform: translateY(0);   /* Back to normal position */
	}

	/* Bouncing animation for winner text */
	@keyframes bounce {
		from {
			transform: translateY(0);    /* Start position */
		}
		to {
			transform: translateY(-10px); /* Move up 10px */
		}
	}

	/* Mobile responsive - smaller screens */
	@media (max-width: 600px) {
		h1 {
			font-size: 2rem;        /* Smaller title */
		}

		.board {
			grid-template-columns: repeat(3, 90px); /* Smaller cells */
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
```

---

## 🎯 Key Concepts to Remember

### 1. Reactive State with `$state()`
```typescript
let count = $state(0);  // When count changes, page updates automatically!
```

### 2. Conditional Rendering
```svelte
{#if condition}
  <!-- Show this -->
{:else}
  <!-- Show that -->
{/if}
```

### 3. Loops
```svelte
{#each items as item, index}
  <!-- Repeat for each item -->
{/each}
```

### 4. Event Handlers
```svelte
<button onclick={handleClick}>Click me</button>
```

### 5. Conditional Classes
```svelte
<div class:active={isActive}>...</div>
```

---

## 📝 Exercise: Trace a Game Move

Let's trace what happens when Player X clicks the top-left cell (index 0):

1. **User clicks cell 0**
2. **`handleClick(0)` is called**
3. **Check if move is valid**: ✓ No winner, not draw, cell empty
4. **Place mark**: `board[0] = 'X'`
5. **Check for winner**: `checkWinner()` returns `false` (only 1 X so far)
6. **Check for draw**: `board.every(...)` returns `false` (only 1 cell filled)
7. **Switch player**: `currentPlayer = 'O'`
8. **Page updates automatically** because we changed `$state()` variables!

Now it's Player O's turn! 🎮

---

## 🚀 Next Steps

1. **Play the game** and see how it feels
2. **Change some colors** in the CSS
3. **Add a feature** from the README challenges
4. **Break something** and fix it (best way to learn!)

Happy coding! 🎉

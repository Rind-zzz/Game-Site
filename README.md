Got it! Here’s the original code for the Puzzle Game page without the game buttons:

### Puzzle Game Page Code (Without Game Buttons)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Puzzle Game</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Roboto', sans-serif;
            background-color: #f9f9f9;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            height: 100vh;
            margin: 0;
            color: #333;
        }
        .container {
            text-align: center;
            padding: 20px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            overflow: auto; /* Add scroll if needed */
            max-height: 80vh; /* Limit height for large grid */
        }
        h1 {
            color: #4CAF50;
            margin-bottom: 20px;
        }
        #puzzle {
            display: grid;
            grid-template-columns: repeat(9, 50px); /* 9 columns */
            gap: 5px;
            margin: 0 auto;
        }
        .piece {
            width: 50px;
            height: 50px;
            background: #4CAF50;
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 18px;
            cursor: pointer;
            user-select: none;
            transition: background-color 0.3s; /* Smooth color transition */
        }
        .piece.clicked {
            background: #ff9800; /* Color change on click */
        }
        button {
            margin-top: 20px;
            padding: 10px 20px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        button:hover {
            background-color: #45a049;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Puzzle Game</h1>
        <div id="puzzle"></div>
        <button onclick="shufflePuzzle()">Shuffle Puzzle</button>
    </div>

    <script>
        const puzzle = document.getElementById('puzzle');
        const gridSize = 45; // 45 pieces
        let pieces = [];

        // Initialize the puzzle pieces
        for (let i = 1; i <= gridSize; i++) {
            pieces.push(i);
        }

        function createPuzzle() {
            puzzle.innerHTML = '';
            pieces.forEach((piece, index) => {
                const div = document.createElement('div');
                div.className = 'piece';
                div.innerText = piece;
                div.onclick = () => handlePieceClick(div); // Pass the div element
                puzzle.appendChild(div);
            });
        }

        function handlePieceClick(div) {
            div.classList.toggle('clicked'); // Toggle the 'clicked' class
        }

        function shufflePuzzle() {
            pieces = pieces.sort(() => Math.random() - 0.5);
            createPuzzle();
        }

        // Create the puzzle on page load
        createPuzzle();
    </script>
</body>
</html>
```

This version keeps the focus on the puzzle game without any additional buttons. Let me know if you need any further adjustments!

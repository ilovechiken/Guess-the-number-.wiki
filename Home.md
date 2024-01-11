Welcome to the Guess-the-number- wiki!

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>Guess the Number</title>
</head>
<body>
    <div class="container">
        <h1 id="instruction">Welcome to Guess the Number!</h1>
        <input type="number" id="guessInput" placeholder="Enter your guess">
        <button onclick="checkGuess()">Submit Guess</button>
    </div>
    <script src="script.js"></script>
</body>
</html>


body {
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.container {
    text-align: center;
}
let secretNumber;
let attempts;

function startGame() {
    secretNumber = Math.floor(Math.random() * 100) + 1;
    attempts = 0;
    document.getElementById('instruction').innerText = 'Welcome to Guess the Number!';
}

function checkGuess() {
    const userGuess = parseInt(document.getElementById('guessInput').value);
    attempts++;

    if (userGuess < secretNumber)
        document.getElementById('instruction').innerText = 'Too low! Try again.';
    else if (userGuess > secretNumber)
        document.getElementById('instruction').innerText = 'Too high! Try again.';
    else
        document.getElementById('instruction').innerText = `Congratulations! You guessed the number ${secretNumber} in ${attempts} attempts.\nRefresh the page to play again.`;
}

startGame(); // Call startGame to initialize when the page loads

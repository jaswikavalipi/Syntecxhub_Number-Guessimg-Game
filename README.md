Number Guessing Game`

A fun Python console game where the computer randomly selects a number, and the player has to guess it!
The game gives hints — “Too high” or “Too low” — until the correct number is guessed.

🕹️ How It Works

The computer randomly chooses a number within a specific range (e.g., 1–100).

The player enters guesses one by one.

After each guess, the program provides feedback:

Too high if the guess is above the number

Too low if the guess is below the number

The game counts how many attempts it takes to guess correctly.

The player can play again after winning!

⚙️ Features

Random number generation using Python’s random module

Interactive user input

Hints for each guess

Tracks number of attempts

Option to play again

🧠 Concepts Used

Loops (while)

Conditionals (if-elif-else)

Random module (random.randint())

User input and print statements

🚀 How to Run

Make sure you have Python 3 installed.

Save the script as number_guessing_game.py.

Run the program in your terminal:

python number_guessing_game.py

💡 Example Output
Welcome to the Number Guessing Game!
I'm thinking of a number between 1 and 100.
Enter your guess: 45
Too low! Try again.
Enter your guess: 78
Too high! Try again.
Enter your guess: 60
Congratulations! You guessed the number in 3 attempts!

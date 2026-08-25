# Number-Guessing
Problem Statement
Create a Python game where the computer generates a secret random number, and the user has up to 5 attempts to guess it correctly.

 ❓ Questions & Answers

1. How will you generate a random number and set the range?
Use Python's built-in `random` module:
* `import random`
* `secret_number = random.randint(1, 100)` sets a secret number between 1 and 100.

2. How do you limit the game to 5 attempts?
Set a variable `attempts = 5` and use a `while attempts > 0:` loop to control the gameplay.

 3. How do you subtract an attempt after each guess?
Inside the loop, subtract 1 after every guess using `attempts -= 1` (or `attempts = attempts - 1`).

 4. How will you show the 'YOU WON!' and 'YOU LOST!' messages?
* **YOU WON!**: Triggered with `print("YOU WON!")` inside an `if guess == secret_number:` block, followed by `break` to exit the loop.
* **YOU LOST!**: Displayed using `print("YOU LOST!")` after the loop finishes if `attempts` reach 0 without a correct guess.


#💻 Python Code

```python
import random

secret_number = random.randint(1, 100)
attempts = 5

print("Welcome to the Number Guessing Game!")
print("Guess a number between 1 and 100. You have 5 attempts.")

while attempts > 0:
    guess = int(input(f"\nAttempts left ({attempts}). Enter your guess: "))
    
    if guess == secret_number:
        print("🎉 YOU WON! You guessed the correct number!")
        break
    elif guess < secret_number:
        print("Too low!")
    else:
        print("Too high!")
        
    attempts -= 1

if attempts == 0:
    print(f"\n❌ YOU LOST! The correct number was {secret_number}.")

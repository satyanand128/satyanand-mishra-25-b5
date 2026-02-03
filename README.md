import random

def number_guessing_game():
    """
    A simple number guessing game where the player tries to guess
    a randomly generated number between 1 and 100.
    """
    print("🎯 Welcome to the Number Guessing Game!")
    print("I have selected a number between 1 and 100.")
    print("Try to guess it in as few attempts as possible.\n")

    # Generate a random number between 1 and 100
    secret_number = random.randint(1, 100)
    attempts = 0

    while True:
        try:
            guess = int(input("Enter your guess: "))
            
            # Validate range
            if guess < 1 or guess > 100:
                print("⚠ Please enter a number between 1 and 100.")
                continue

            attempts += 1

            if guess < secret_number:
                print("📉 Too low! Try again.")
            elif guess > secret_number:
                print("📈 Too high! Try again.")
            else:
                print(f"🎉 Congratulations! You guessed it in {attempts} attempts.")
                break

        except ValueError:
            print("❌ Invalid input. Please enter an integer.")

if __name__ == "__main__":
    number_guessing_game()

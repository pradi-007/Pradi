def calculator():
    print("\n--- Calculator ---")
    a = float(input("Enter first number: "))
    b = float(input("Enter second number: "))
    op = input("Choose operation (+, -, *, /): ")

    if op == '+':
        print("Result:", a + b)
    elif op == '-':
        print("Result:", a - b)
    elif op == '*':
        print("Result:", a * b)
    elif op == '/':
        if b != 0:
            print("Result:", a / b)
        else:
            print("Error: Cannot divide by zero")
    else:
        print("Invalid operation")


def notes():
    print("\n--- Simple Notes ---")
    text = input("Write your note: ")
    with open("notes.txt", "a") as f:
        f.write(text + "\n")
    print("Note saved in notes.txt")


import random
import string

def password_generator():
    print("\n--- Password Generator ---")
    length = int(input("Enter password length: "))
    chars = string.ascii_letters + string.digits + string.punctuation
    password = ''.join(random.choice(chars) for _ in range(length))
    print("Generated Password:", password)


def main():
    while True:
        print("\n====== Universal Tool ======")
        print("1. Calculator")
        print("2. Notes")
        print("3. Password Generator")
        print("4. Exit")

        choice = input("Choose an option: ")

        if choice == '1':
            calculator()
        elif choice == '2':
            notes()
        elif choice == '3':
            password_generator()
        elif choice == '4':
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")


main()

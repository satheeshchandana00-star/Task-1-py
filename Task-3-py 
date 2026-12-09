import random
import string

print("Password Generator")
length = int(input("Enter password length: "))

print("\nSelect complexity level:")
print("1. Letters only")
print("2. Letters and Numbers")
print("3. Letters, Numbers, and Symbols")

choice = input("Enter choice (1/2/3): ")

if choice == '1':
    characters = string.ascii_letters
elif choice == '2':
    characters = string.ascii_letters + string.digits
elif choice == '3':
    characters = string.ascii_letters + string.digits + string.punctuation
else:
    print("Invalid choice! Using default (Letters + Numbers + Symbols).")
    characters = string.ascii_letters + string.digits + string.punctuation

password = ''.join(random.choice(characters) for _ in range(length))

print("\nGenerated Password:", password)]]
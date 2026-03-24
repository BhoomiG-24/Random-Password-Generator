password_generator.py
# Random Password Generator
import random
import string
pass_len = 8
char_values = string.ascii_letters + string.digits + string.punctuation
password = ""
for i in range(pass_len):
    password += random.choice(char_values)

print("Your Random Password is:", password)

git add password_generator.py
git commit -m "Added random password generator"
git push

Features
Generates strong random passwords
Uses letters, numbers, and symbols
Easy to customize password length

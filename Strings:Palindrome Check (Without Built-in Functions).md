# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
s = "google"

rev = s[::-1]

print("Original string:", s)

print("Reversed string:", rev)

if s == rev:

print("The string is a palindrome")
else:

print("The string is not a palindrome")
```
## Output
<img width="593" height="320" alt="Screenshot 2026-12-21 183558" src="https://github.com/user-attachments/assets/041d8471-b3b1-450d-babc-61570f56a0d7" />


## Result
Thus, the Python program to check whether the given string is a palindrome or not without using built-in palindrome checking functions was executed successfully and the output was verified.

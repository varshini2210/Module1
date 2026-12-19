# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
```python
num = int(input("Enter an integer: "))


if num % 2 == 0:

    print(f"{num} is even.")

else:

    print(f"{num} is odd.")
```

## Output
```text
Enter an integer:

7 is odd.
```

## Result
Succesfully wrote a Python program to check whether the given number is **odd** or **even** using if...else statements.


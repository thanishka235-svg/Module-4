# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
<img width="621" height="276" alt="Screenshot 2026-12-19 210423" src="https://github.com/user-attachments/assets/1e434cb7-ec6a-428f-a40a-0974c0b2fd44" />


## Output
You're out of list range

## Result
The program defines integer list list1 and uses a try-except IndexError block when accessing list1[5], catching the out-of-range index error and printing "You're out of list range" instead of crashing.

## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
<img width="695" height="302" alt="Screenshot 2026-12-19 210146" src="https://github.com/user-attachments/assets/18ed979d-0b3e-4a01-8d34-7b6e8ea6651d" />




## Output
Merged dictionary: {'a': 1, 'b': 2, 'c': 30, 'd': 4}

## Result
The Python program defines merge(dict1, dict2) using dictionary unpacking (**) to combine key-value pairs from both dictionaries into a new dictionary, with values from dict2 overwriting matching keys from dict1.

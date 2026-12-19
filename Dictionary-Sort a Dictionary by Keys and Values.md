# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program

<img width="666" height="570" alt="Screenshot 2026-12-19 210307" src="https://github.com/user-attachments/assets/64ab79ba-e25d-4b76-82df-c57526c65578" />


## Sample Output
Original dictionary: {'b': 'mango', 'a': 'banana', 'c': 'apple', 'd': 'grape'}
Sorted by keys (alphabetical): {'a': 'banana', 'b': 'mango', 'c': 'apple', 'd': 'grape'}
Sorted by values (alphabetical): {'c': 'apple', 'a': 'banana', 'd': 'grape', 'b': 'mango'}

## Result
The Python program sorts a dictionary's key-value pairs in alphabetical order by keys using dict(sorted(dictionary.items())) and in alphabetical order by values using dict(sorted(dictionary.items(), key=lambda item: item[1])), then displays the original and sorted dictionaries.


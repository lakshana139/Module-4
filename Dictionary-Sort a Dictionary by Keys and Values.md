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
```
d = {'a': 'banana', 'c': 'apple', 'b': 'mango'}

print("Original:", d)

# Sort by Keys
sorted_keys = dict(sorted(d.items()))
print("Sorted by Keys:", sorted_keys)

# Sort by Values
sorted_values = dict(sorted(d.items(), key=lambda item: item[1]))
print("Sorted by Values:", sorted_values)
```
## Sample Output
```
Original: {'a': 'banana', 'c': 'apple', 'b': 'mango'}
Sorted by Keys: {'a': 'banana', 'b': 'mango', 'c': 'apple'}
Sorted by Values: {'c': 'apple', 'a': 'banana', 'b': 'mango'}
```
## Result
Thus the python program is excecuted and verified.

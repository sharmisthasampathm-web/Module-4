## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

Add code here
dict1 = {"name": "Alex", "age": 15}
dict2 = {"age": 16, "city": "London"}

def merge(dict1, dict2):
    return {**dict1, **dict2}

merged_dict = merge(dict1, dict2)
print(merged_dict)
## Output
<img width="496" height="55" alt="image" src="https://github.com/user-attachments/assets/277b8a1b-3ade-40fc-b489-658389999b4d" />

## Result
Hence from the above program we can merges two dictionaries into one dictionary.

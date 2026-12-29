# Python_-Assignment_-1
Data Structures - Strings &amp; Tuples 
# Python Assignment 1: Data Structures - Strings & Tuples

Hands-on Python practice covering **String Concatenation**, **Indexing & Slicing**, **String Methods**, and **Tuple Operations**.

## Tools & Environment
- Python 3
- Jupyter Notebook
- GitHub

---

## 1. String Concatenation

### Task
Concatenate `"Hello"`, a name entered by the user via `input()`, and `", welcome to Python programming"`.

### Code
```python
s1 = "Hello"
name = input("Enter your Name: ")
msg = s1 + " " + name
print(msg)

s3 = ", welcome to Python programming"
full_msg = msg + s3
print(full_msg)
```

---

## 2. String Slicing and Indexing

### Task
Using `full_msg` from Section 1:
- **a.** Print the first character.
- **b.** Print the last character.
- **c.** Print the first 5 characters.
- **d.** Print the last 11 characters.
- **e.** Print the string in reverse.
- **f.** Slice and print the word `"Python"`.

### Code
```python
print(full_msg[0])          # a. First character
print(full_msg[-1])         # b. Last character
print(full_msg[:5])         # c. First 5 characters
print(full_msg[-11:])       # d. Last 11 characters
print(full_msg[::-1])       # e. Reversed string

start = full_msg.index("Python")
print(full_msg[start:start + len("Python")])  # f. "Python"
```

---

## 3. String Methods

### Task
Using `strM = "Python beginner tutorial"`:
- **a.** Convert to uppercase.
- **b.** Convert to lowercase.
- **c.** Use `capitalize()` and return to the original input form.
- **d.** Count the total number of occurrences of `'t'`.
- **e.** Replace all occurrences of `"Python"` with `"Machine Learning"`.

### Code
```python
strM = "Python beginner tutorial"

print(strM.upper())                                   # a. Uppercase
print(strM.lower())                                   # b. Lowercase
print(strM.capitalize())                              # c. Capitalize
print(strM.count("t"))                                # d. Count of 't'

strM_replaced = strM.replace("Python", "Machine Learning")
print(strM_replaced)                                  # e. Replace
```

---

## 4. Tuples (Creation, Modification and Access)

### Task
Create 1st tuple `(10, 20, 30)` and 2nd tuple `(40, 50, 60)`:
- **a.** Concatenate and store in `t_combine`.
- **b.** Repeat the elements of `t_combine` 3 times.
- **c.** Access the 3rd element from `t_combine`.
- **d.** Access the first three elements from `t_combine`.
- **e.** Access the last three elements from `t_combine`.

### Code
```python
t1 = (10, 20, 30)
t2 = (40, 50, 60)

t_combine = t1 + t2          # a. Concatenate
print(t_combine)

print(t_combine * 3)         # b. Repeat 3 times
print(t_combine[2])          # c. 3rd element
print(t_combine[:3])         # d. First 3 elements
print(t_combine[-3:])        # e. Last 3 elements
```

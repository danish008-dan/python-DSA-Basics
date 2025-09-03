📌 Python DSA Basics

This repository contains the basics of Data Structures in Python:

List

Tuple

Set

Dictionary

Each data structure is explained with theory + code examples to help beginners understand easily.

📝 1. List in Python

✅ Ordered, Mutable, Allows Duplicates, Can store multiple datatypes

# Creating lists
l1 = [10, 30, 40, 20, 60, 50, 60, 90, 60, 80, 70]
l2 = [12.99, "danish", True, 30]

# List operations
l1.append(1111)                # Add element at the end
l2.extend([122, False, 'khatri'])  # Extend list
l1.insert(1, 'hello')          # Insert at index
l2.remove(12.99)               # Remove element by value

print(l1[1])                   # Access element by index

✅ Key Points

Mutable → we can add, update, or delete elements.

Allows duplicates (e.g., multiple 60 in l1).

Maintains order → insertion order is preserved.

📝 2. Tuple in Python

✅ Ordered, Immutable, Allows Duplicates, Can store multiple datatypes

t1 = (10, 20, 50, 40, 90, 70, 20, 80, 20, 20)
t2 = ('danish', 12.999, False, 20)

# Tuple operations
print(t1[2])           # Access element
print(t2[1:3])         # Slicing
print(t1 + t2)         # Concatenation
print(t1 * 2)          # Repetition

# Tuple functions
print(len(t1))         # Length
print(max(t1))         # Max value
print(min(t1))         # Min value
print(sum(t1))         # Sum of values
print(sorted(t1))      # Sorted list

# Tuple methods
print(t1.count(20))    # Count occurrences
print(t2.index(12.999))# Find index

✅ Key Points

Immutable → cannot modify after creation.

Useful for fixed data like coordinates, dates, etc.

📝 3. Set in Python

✅ Unordered, Unique Values Only, Mutable

s1 = {1, 2, 3, 4, 5}
s2 = {4, 5, 6, 7, 8}

# Set operations
print(s1.union(s2))           # Union
print(s1.intersection(s2))    # Intersection
print(s1.difference(s2))      # Difference

s1.add(10)                    # Add element
s2.remove(8)                  # Remove element
s1.pop()                      # Remove random element

✅ Key Points

No duplicates allowed.

Unordered → elements don’t have a fixed position.

Very useful in mathematical operations like union, intersection.

📝 4. Dictionary in Python

✅ Unordered, Key-Value Pairs, Keys must be unique

d1 = {
    "name": "Danish",
    "age": 19,
    "is_student": True,
    "skills": ["Python", "C++", "ML"]
}

# Accessing values
print(d1["name"])             # Access by key
print(d1.get("skills"))       # Access safely

# Adding/Updating values
d1["age"] = 20
d1["city"] = "Rajasthan"

# Removing values
d1.pop("is_student")

# Dictionary methods
print(d1.keys())      # All keys
print(d1.values())    # All values
print(d1.items())     # All key-value pairs

# Iterating dictionary
for key, value in d1.items():
    print(f"{key} ➝ {value}")

✅ Key Points

Stores data in key-value pairs.

Keys must be unique.

Very useful for mapping, configurations, and structured data.

🎯 Summary
Data Structure	Ordered?	Mutable?	Duplicates?	Example Usage
List	✅ Yes	✅ Yes	✅ Yes	Dynamic arrays, collections
Tuple	✅ Yes	❌ No	✅ Yes	Fixed data, coordinates
Set	❌ No	✅ Yes	❌ No	Unique items, mathematical operations
Dictionary	❌ No	✅ Yes	Keys: ❌, Values: ✅	Key-value mapping

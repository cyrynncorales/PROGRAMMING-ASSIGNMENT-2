# 📘 Data Processing Problems (Python & NumPy)

This repository contains solutions for two NumPy problems:

1. **Normalization of a random 5×5 ndarray**  
2. **Finding numbers divisible by 3 from a 10×10 ndarray of squares**

---

## 🔹 Problem 1 — Normalization

**Description**  
Normalization centers and scales data so that it has mean 0 and standard deviation 1.  

**Formula:**  
Z = (X - mean) / std  

where:  
- X = input array  
- mean = average of the array  
- std = standard deviation  

**Code:**

```python
import numpy as np

# Create a random 5x5 ndarray
X = np.random.rand(5, 5)

# Compute mean and standard deviation
mean = X.mean()
std = X.std()

# Normalize using the formula
X_normalized = (X - mean) / std

# Save normalized array
np.save("X_normalized.npy", X_normalized)

# Print verification
print("Original Array:\n", X)
print("Mean:", mean)
print("Std:", std)
print("Normalized Array:\n", X_normalized)
```

---


## 🔹 Problem 2 — Divisible by 3

**Description**  
Create a 10×10 ndarray of the squares of the first 100 positive integers.  
From this array, extract all numbers divisible by 3 and save them.

---

### 📝 Code

```python
import numpy as np

# Step 1: Generate numbers 1 to 100
numbers = np.arange(1, 101)

# Step 2: Square them
squares = numbers ** 2

# Step 3: Reshape into 10x10
A = squares.reshape(10, 10)

# Step 4: Extract values divisible by 3
div_by_3 = A[A % 3 == 0]

# Step 5: Save results
np.save("div_by_3.npy", div_by_3)

# Print verification
print("10x10 Squares:\n", A)
print("Divisible by 3:\n", div_by_3)



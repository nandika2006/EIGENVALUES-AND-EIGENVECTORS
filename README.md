# EIGENVALUES-AND-EIGENVECTORS
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
#### Step 1:
Import the NumPy library using import numpy as np.
#### Step 2:
Get the elements of the matrix from the user and store them in a NumPy array.
#### Step 3:
Using the np.linalg.eig(), we get two results (first is eigenvalue and second is eigenvector) of the given matrix.
### Step 4:
Display the calculated eigenvalues and eigenvectors using the print() statement.

## Program:
```
#Program to find the eigen values and eigen vectors.
#Developed by: NANDIKA S
#RegisterNumber: 212224230175
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
matrix = np.array([
    [4, 2],
    [2, 4]
])
eigenvalues, eigenvectors = np.linalg.eig(matrix)
print(f"Eigen values are {eigenvalues} and Eigen Vectors are {eigenvectors}")

```



## Output:
<img width="1255" height="371" alt="Screenshot 2026-12-11 140028" src="https://github.com/user-attachments/assets/dfd5d16d-ec91-45e4-a0f4-bdfa00c8bfae" />


## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program

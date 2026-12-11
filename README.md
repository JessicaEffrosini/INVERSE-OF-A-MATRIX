# INVERSE-OF-A-MATRIX
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
Step1 :
Step 1: Import the NumPy module to use the built-in functions for matrix calculations.

Step 2: Define the given square matrix using np.array().

Step 3: Use the np.linalg.inv() function to calculate the inverse of the given matrix.

Step 4: Store the calculated inverse in a variable.

Step 5: Display the inverse matrix using the print() statement.

Step 6: End the program.

## Program:
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array([[1,0,3],[-1,2,-2],[2,3,-1]])
b=np.linalg.inv(a)
print(b)
```
## Output:
<img width="1262" height="852" alt="image" src="https://github.com/user-attachments/assets/bef5ee22-b017-4787-a5df-c514453f6e98" />

## Result:
Thus the inverse of given matrix is successfully solved using python program


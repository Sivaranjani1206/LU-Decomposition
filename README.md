# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
### (i) To Find the Lower (L) and Upper (U) Triangular Matrices
### 1. Start the program.
### 2. Import the NumPy library as np.
### 3. Import the lu() function from the scipy.linalg module.
### 4. Read the input matrix and store it in variable A using np.array().
### 5. Apply lu(A) to perform LU decomposition.
### 6. Store the permutation matrix, lower triangular matrix and upper triangular matrix in P, L and U, respectively.
### 7. Display the lower triangular matrix L and upper triangular matrix U.
### 8. Stop the program.

### (ii) To Find the Solution Using LU Decomposition
### 1. Start the program.
### 2. Import the NumPy library as np.
### 3. Import lu() functions from the scipy.linalg module.
### 4. Read the coefficient matrix A and right-hand-side vector b using np.array().
### 5. Apply lu_factor(A) to calculate the LU factorization of matrix A.
### 6. Store the LU factorization and pivot information in lu and piv.
### 7. Apply lu_solve((lu, piv), b) to solve the system of linear equations.
### 8. Store the solution in variable X.
### 9. Display the solution matrix X.
### 10. Stop the program.

## Program:
(i) To find the L and U matrix
```
'''Program to find L and U matrix using LU decomposition.
Developed by: SIVARANJANI M
RegisterNumber: 212225220099'''

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
'''Program to solve a matrix using LU decomposition.
Developed by: SIVARANJANI M
RegisterNumber: 212225220099
'''

# To print X matrix (solution to the equations)
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor,lu_solve
A=np.array(eval(input()))
b=np.array(eval(input()))
lu,piv=lu_factor(A)
X=lu_solve((lu,piv),b)
print(X)
```

## Output:

<img width="1290" height="758" alt="Screenshot 2026-11-01 160355" src="https://github.com/user-attachments/assets/72ad0fcb-53ca-41c0-9067-61166c20b466" />
<img width="1292" height="877" alt="Screenshot 2026-11-01 160417" src="https://github.com/user-attachments/assets/11282c98-64b2-4115-a5e9-5b0db0d7bd98" />
<img width="1292" height="700" alt="Screenshot 2026-11-01 160429" src="https://github.com/user-attachments/assets/e3f553f9-e3b5-4eea-a475-b78a9c93045e" />


## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.


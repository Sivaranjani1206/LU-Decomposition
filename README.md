# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
### i)

### Import numpy as np and from scipy.linalg import lu
### using np.array store matrix in variable matrix
### using lu(),we can find lower triangular matrix and upper triangular matrix
### print the lower triangular matrix and upper triangular matrix
### (ii)

### Import numpy as np and from scipy.linalg import lu
### using np.array store matrix in variable matrix
### using lu_solve() the LU decomposition of matrix can be found
### using lu_solve(),we can find the solution
### print the solution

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


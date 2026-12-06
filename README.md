# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
	1. Get the input matrix using np.array()   
    2. Find the 2-norm of the matrix using np.linalg.norm()
	3. Print the norm of the matrix in two decimal places.
## Program:
```Python
# Register No:212224110048
# Developed By:Vaishnavi R Nair
# 1-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,1)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)



# 2-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,2)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)



# Infinity Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,np.inf)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)




```
## Output:
### 1-Norm of a Matrix
<img width="1472" height="922" alt="image" src="https://github.com/user-attachments/assets/1d2e2997-a638-424f-bc2c-44948e002f0d" />


### 2-Norm of a Matrix
<img width="1545" height="937" alt="image" src="https://github.com/user-attachments/assets/8e3664d8-f7b9-44fc-b044-d587b72fc78c" />


### Infinity Norm of a Matrix
<img width="1330" height="883" alt="image" src="https://github.com/user-attachments/assets/842aaec9-6045-4876-8c1c-9257ea56b50d" />


## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.

This Wiki will provide an introduction on how to perform 2x2 matrix multiplication using a 3x3 CGRA in VectorCGRA.  
Code please refer to: [CgraSystolicArrayRTL.py](https://github.com/tancheng/VectorCGRA/blob/da53765e53a2a5d8a41782da45d1000db17825f0/systolic/CgraSystolicArrayRTL.py) and [Cgra3x3MemRightAndBottomRTL_matmul_2x2_test.py](https://github.com/tancheng/VectorCGRA/blob/da53765e53a2a5d8a41782da45d1000db17825f0/systolic/test/Cgra3x3MemRightAndBottomRTL_matmul_2x2_test.py).

1. 2x2 matmul sample

![Screenshot from 2025-02-21 00-24-49](https://github.com/user-attachments/assets/d9a4e834-9e64-4003-8457-af68d2297703)

2. Port direction and corresponding id in tile  
(Will add Tile introduction later.)  

![Screenshot from 2025-02-21 00-25-44](https://github.com/user-attachments/assets/96dbc3cb-9d86-4ab4-aa81-4fe9a8df8518)

3. Input matrix  

![Screenshot from 2025-02-21 00-26-25](https://github.com/user-attachments/assets/d3da9cfd-5e5e-4d6c-b483-8ebf8be999c8)

4. Weight matrix  

![weight stationary systolic array](https://github.com/user-attachments/assets/dcbab927-db3a-4bc0-ad01-ba55926d8376)

5. Output
Finally output the expected_out [14 20, 30 44] in the right part.



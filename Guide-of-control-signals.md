**Sample code:** https://github.com/tancheng/VectorCGRA/blob/da7c7164eb87f83f19d1d91edb23fd90c26893d3/cgra/test/CgraRTL_test.py#L339-L361

First, this comes from @tancheng 's structure of Tile, as below:
![Image](https://github.com/user-attachments/assets/7ed6af19-d13d-407d-84ca-84b438c89d4f)

Secondly, two conditions need to be considered in this code: the variable's **position** in the array and the **number in parentheses**. To illustrate this clearly, I've drawn a simplified Tile structure diagram. Tiles are interconnected with each other as in the diagram below:
![Image](https://github.com/user-attachments/assets/b8b562e2-5ce5-4e4c-a284-75542aa0d093)

More details about single Tile below:
![Image](https://github.com/user-attachments/assets/5c5969ad-5fa7-4946-a7f2-7c8e262ec51e)

1. Re `[ TileInType(...), ...]`:
Typically, we split the `TileInType` array into two rows for clarity. 
The first four entries in the first row correspond to the `NSWE` (North, South, West, East) outputs from the `routing_xbar` to the tile, while the last four entries in the second row correspond to the four input parameters sent to the `FU` (Functional Unit) for computation.

**First row:**
The **position** of `TileInType` 1, 2, 3, 4 corresponds to the four directional outputs (NSWE) from the `routing_xbar`. The number in parentheses indicates the data source from `routing_xbar`:
```
​1 = North (N)
​2 = South (S)
​3 = West (W)
​4 = East (E)
```
The parameter in `TileInType`'s parentheses can be ​0–4, where ​0 means no connection (unlike `FuOutType`, which only allows ​`0` or `1`—more on this below).

**Second row:**
Similarly, the **position** of `TileInType` 1, 2, 3, 4 corresponds to the four input parameters sent from `routing_xbar` to the `FU`:
```
Position ​1 = first operand input to FU
Position ​2 = second operand input to FU
... and so on.
```
The meaning of the numbers in parentheses remains the same as above.

Regarding FU’s four input parameters:
Normally, two operands are sufficient for computation, but we allocate four slots for flexibility (e.g., auto-increment operations may need only one parameter, while x + y requires two).

------

2. Re [ FuOutType(...), ...]:

The `FuOutType` array is also organized into two rows:

Row 1 corresponds to `fu_xbar` outputs to the tile's NSWE (North, South, West, East) directions
Row 2 corresponds to `fu_xbar` outputs to the FU's four operand inputs (Note: FU can only accept outputs from **either** fu_xbar **or** routing_xbar, not both simultaneously)

Parameter constraints:
FuOutType parameter can be `0` or `1`:
```
0: No output
1: Output enabled
```
Example array:
```
[FuOutType(0), FuOutType(0), FuOutType(1), FuOutType(0),
FuOutType(0), FuOutType(1), FuOutType(0), FuOutType(0)]
```
Interpretation:
The '1' in **Row 1, Position 3** indicates FU computation result is output to the Tile's **West** direction (other 0 values mean no output to other tile directions)
The '1' in **Row 2, Position 2** indicates FU computation result is output to the FU's second operand (no output to other operands)


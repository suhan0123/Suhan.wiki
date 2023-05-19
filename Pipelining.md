### Stage 1: Read Register Values

1. Accept the register addresses rs1 and rs2 as input.
2. Access the registers specified by rs1 and rs2.
3. Retrieve the 16-bit values stored in the registers.
4. Assign the value from rs1 to variable A.
5. Assign the value from rs2 to variable B.

### Stage 2: Perform ALU Operation

1. Accept the ALU function code (func) as input.
2. Based on the value of func, determine the specific ALU operation to be performed (e.g., addition, subtraction, logical operations, etc.).
3. Apply the determined ALU operation to the values stored in variables A and B.
4. Store the result of the ALU operation in variable Z.

### Stage 3: Write Result to Register

1. Accept the register address rd as input.
2. Access the register specified by rd.
3. Write the value of Z into the specified register, overwriting its previous value.
4. Update the register with the new value of Z.

### Stage 4: Write Result to Memory

1. Accept the memory address addr as input.
2. Access the memory location specified by addr.
3. Write the value of Z into the memory location, replacing its previous contents.
4. Update the memory with the new value of Z at the specified address.
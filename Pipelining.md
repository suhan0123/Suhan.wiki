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

### Register Bank:
* The register bank contains 16 registers.
* Each register can store a 16-bit value.
* To specify a register address, 4 bits are required. This means that the register addresses can range from 0 to 15.
* The register addresses "rs1", "rs2", and "rd" provided in the problem statement are assumed to be 4-bit values representing the addresses of the source and destination registers.

### Register Read and Write:
* The pipeline can perform 2 register reads and 1 register write every clock cycle.
* During the register read stage, two register values can be simultaneously accessed and read from the register bank in a single clock cycle.
* During the register write stage, one value can be written back to the register bank.

### Memory Organization:
* The memory is organized as 256 x 16, meaning it has 256 memory locations.
* Each memory location can store a 16-bit value.
* To specify a memory address, 8 bits are required. This allows addressing of memory locations from 0 to 255.
* The memory address "addr" provided in the problem statement is assumed to be an 8-bit value representing the address of the memory location.

### Memory Read:
* Each memory location can be read in a single clock cycle.
* The value stored in a memory location can be retrieved and used in subsequent stages of the pipeline without any additional latency.
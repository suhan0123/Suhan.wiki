# Design Representation
Design representation refers to the process of visually presenting a design from various perspectives or angles. In the context of hardware design using a hardware description language like Verilog, design representation involves creating a visual representation of the design at different levels of abstraction. There are three distinct ways or levels of visualizing a design:

* ## The behavioral level 
It represents the design in terms of its intended function or behavior. At this level, the focus is on the functionality of the design rather than its implementation details. Behavioral models are usually written using a high-level language that captures the overall behavior of the design.

* ## The structural level
It represents the design in terms of its data flow and control signals. This level is more detailed than the behavioral level and captures the internal structure of the design. At this level, the design is broken down into smaller components and the interconnections between these components are described. Structural models are typically used for circuit-level design and can be used to generate gate-level netlists.

* ## The physical level 
It represents the physical implementation of the design using components such as gates, transistors, and wires. This level is used to ensure that the design can be physically realized and meets the design specifications. At this level, the design is described in terms of its layout and placement, and the physical characteristics of the components used.

# Y diagram
The Y-diagram is a way to represent the different viewpoints or design representations of a hardware design, including the behavioral domain, structural domain, and physical domain. The Y-diagram itself has a shape of a Y, with each branch representing one of the three domains. The point where the three branches meet represents the complete design, taking into account all three viewpoints.

![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/92175857/235459064-d342feb0-fb46-44d3-af9a-efb8ad58b88d.png)

The each branch of the Y represents a different level of abstraction. The behavioral domain is the highest level of abstraction, while the structural domain is at a lower level of abstraction, and the physical domain is the lowest level of abstraction. As we move from the behavioral domain to the physical domain, we are moving closer to the actual implementation of the design

## There is two ways of representing Y diagram
### 1. Concentric circle
The concentric circle representation involves drawing circles to represent the different levels of abstraction in the design, starting from the highest level of system behavior down to the lowest level of physical components.

![y_chart](https://user-images.githubusercontent.com/92175857/235463900-b791f44b-31fd-40ad-91be-71c2f6b2d0c5.jpg)

The outermost circle represents highest level of abstraction, while as we move to inner most circle the design becomes more refined.

### 2. Helical structure
 The helical structure, on the other hand, is a more practical representation of the design process that designers follow in practice.

![y_chart](https://user-images.githubusercontent.com/92175857/235464774-6edd90f5-aa59-4e25-847d-345d7d4a0e6a.png)

In the helical structure, designers start with the highest-level algorithm and carry out systematic transformations towards the innermost point of the structure, translating the design from the algorithm to processors, chip floor plans, finite state machines, registers and ALUs, modules, netlists, logic cells, and finally, transistors and polygons. The helical structure is a more natural representation of the top-down design process and reflects the steps that designers actually follow.
[For more information on different terminology in above diagram click here](https://github.com/suhan0123/Suhan/wiki/Different-terminology)

# Behavioral Representation
* Behavioral representation is a type of design representation that describes the functional behavior of a system, without specifying how the system is physically implemented. 
* Specifies how a particular design should respond to a given set of in  puts.
* One of the advantages of using behavioral representation is that it allows designers to work at a high level of abstraction, without getting bogged down in the details of implementation. This can be especially useful in the early stages of the design process, when designers are still exploring different options and trying to identify the most effective solution.
* Some examples for Behavioral representation are Boollean equation, Tables of input and output values, Algorithm
## Example: Full Adder
It has 3 input A,B and Cin and two output sum, carry
![full-adder](https://user-images.githubusercontent.com/92175857/235475771-2d76ca81-dca5-4db9-953f-ebdba924b15c.png)

### Verilog code in behavioral level in terms of boolian expression:

```verilog
module full_adder(
  input A, 
  input B, 
  input Cin, 
  output  Sum, 
  output  Carry
);
  //Boolian expression for Sum
  assign Sum = A ^ B ^ Cin;
  //Boolian expression for Carry
  assign Carry = (A & B) | (A & Cin) | (Cin & B);

endmodule
````
* This Verilog code represents a behavioral-level implementation of a full adder module. A full adder is a combinational circuit that adds three inputs: A, B, and Cin (carry-in), and produces two outputs: Sum (the sum of the three inputs) and Carry (the carry-out).
* This code defines a module named full_adder with five ports: A, B, Cin, Sum, and Carry. A, B, and Cin are input ports, while Sum and Carry are output ports.
* In behavioral level code for full adder the behavior of adder is specified in the code using the Boolian equation of Sum and Carry

### Test bench
This Verilog code represents a testbench module for the full adder module. A testbench is used to verify the functionality of a design by providing input stimuli and observing the corresponding outputs.

```verilog
module testbench();
  reg A, B, Cin;
  wire Sum, Carry;

  // Instantiate the full adder
  full_adder FA(A, B, Cin, Sum, Carry);

  // Apply input values
  initial begin
    A = 0; B = 0; Cin = 0;
    #5 A = 1;
    #5 B = 1;
    #5 Cin = 1;
    #5 $finish;
  end

endmodule
```

1. The testbench module is declared using the module keyword: module testbench();

2. Registers and wires are declared to connect to the inputs and outputs of the full adder module:
   * reg A, B, Cin; declares three registers A, B, and Cin to store input values.
   * wire Sum, Carry; declares two wires Sum and Carry to connect to the output ports of the full adder.

3. The full adder module is instantiated within the testbench module:
   * full_adder FA(A, B, Cin, Sum, Carry); instantiates the full_adder module and connects its input and output ports to the corresponding registers and wires.

4. Input values are applied to the registers using an initial block:
   * initial begin marks the start of the initial block.
   * A = 0; B = 0; Cin = 0; initializes the input registers A, B, and Cin with the value 0.
   * #5 A = 1; after a delay of 5 simulation time units, the value of A is changed to 1.
   * #5 B = 1; after another delay of 5 simulation time units, the value of B is changed to 1.
   * #5 Cin = 1; after yet another delay of 5 simulation time units, the value of Cin is changed to 1.
   * #5 $finish; after another delay of 5 simulation time units, the simulation is terminated using the $finish system task.

5. The endmodule statement marks the end of the testbench module.

### Waveform

![Screenshot 2023-05-01 212721](https://user-images.githubusercontent.com/92175857/235483771-2dec676f-d966-4482-b481-7c2e07fcc979.png)

### synthesis

![beh_aader](https://github.com/suhan0123/Suhan/assets/92175857/3ebc79ea-5d3d-4d85-9370-1d75e991fad0)

# Structural representation
* It requires Knowledge of how components are interconnected

## Example Full Adder

![full-adder-circuit](https://user-images.githubusercontent.com/92175857/235558473-417e78f2-f9d4-47b7-be76-4b52b5b21915.png)

### Gate level verilog Code
```verilog
module full_adder(A, B, Cin, Sum, Cout);
    input A, B, Cin;
    output Sum, Cout;
    //Intermediate wire
    wire x1, x2, x3;
    //Gate level discription of full adder
    xor(x1, A, B);      
    xor(Sum, x1, Cin);  
    and(x2, A, B);      
    and(x3, x1, Cin);   
    or(Cout, x2, x3);     
         
endmodule
```

### Waveforms

![Screenshot 2023-05-01 220855](https://user-images.githubusercontent.com/92175857/235558758-5677fae3-08c6-4bfd-b8b8-cd85d85a669b.png)

### Synthesis

![str_adder](https://github.com/suhan0123/Suhan/assets/92175857/c194e12a-4ba7-4751-b895-39115a56f4eb)

## Example: 4-bit ripple carry adder

![Screenshot 2023-05-17 142327](https://github.com/suhan0123/Suhan/assets/92175857/b464bb0d-d64b-46be-948e-4f0973ed40c0)

```verilog
// Behavioral level code for single block of full adder 
module full_adder(
  input In1, 
  input In2, 
  input Cin, 
  output  Sum, 
  output  Cout
);
  //Boolian expression for sum
  assign Sum = In1 ^ In2 ^ Cin;
  //Boolian expression for cary
  assign Cout = (In1 & In2) | (In2 & Cin) | (Cin & In1);

endmodule

// Structural level code representing interconnection between full adder blocks
module Adder4bit(A,B,Cin,Sum,Cout);
  input  [3:0]  A,B;
  input         Cin;
  output  [3:0] Sum;
  output        Cout;
  wire [2:0] transferC;
  full_adder FA1 ( .In1(A[0]),.In2(B[0]),.Cin(Cin),.Sum(Sum[0]),.Cout(transferC[0]));
  full_adder FA2 ( .In1(A[1]),.In2(B[1]),.Cin(transferC[0]),.Sum(Sum[1]),.Cout(transferC[1]));
  full_adder FA3 ( .In1(A[2]),.In2(B[2]),.Cin(transferC[1]),.Sum(Sum[2]),.Cout(transferC[2]));
  full_adder FA4 ( .In1(A[3]),.In2(B[3]),.Cin(transferC[2]),.Sum(Sum[3]),.Cout(Cout));

endmodule  
```
The above code is a combination of behavioral and structural level, the full adder block is represented in the behavioral level and the connection between four full adder blocks is represented in the structural level.
## Test bench
```verilog
`timescale 1ns / 1p
module Adder4bit_tb;
   // Inputs
   reg [3:0] A;
   reg [3:0] B;
   reg Cin;
   // Outputs
   wire [3:0] Sum;
   wire Cout;
   
// Instantiate the Unit Under Test (UUT)
  Adder4bit uut (.A(A),.B(B),.Cin(Cin),.Sum(Sum),.Cout(Cout));
  initial begin
    // Initialize Inputs
    A    = 4'b0;
    B    = 4'b0;
    Cin  = 4'b0;
    // Wait 100 ns for global reset to finish
    #100;
    // Add stimulus here
    A    = 4'd1;
    B    = 4'd2;
    Cin  = 4'b0;
    #100;
    A    = 4'd2;
    B    = 4'd2;
    Cin  = 4'b0;
    #100;
    A    = 4'd2;
    B    = 4'd3;
    Cin  = 4'b0;
    #100;
    A    = 4'd1;
    B    = 4'd1;
    Cin  = 4'b1;
    #100;
    A    = 4'd9;
    B    = 4'd9;
    Cin  = 4'b0; 
    #100 $finish;
  end
endmodule
```
## Waveform:

![ripple_wave](https://github.com/suhan0123/Suhan/assets/92175857/9f759977-ca98-43b0-9566-f185bc121e6b)

## Synthesis:

![ripple_rtl](https://github.com/suhan0123/Suhan/assets/92175857/dabf0194-9828-4ad4-93e1-8d55683bfe00)

  




  






  

   

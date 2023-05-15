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
  assign Sum = In1 ^ In2 ^ Cin;
  //Boolian expression for Carry
  assign Cout = (A & B) | (A & Cin) | (Cin & B);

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
Certainly! Here's a point-by-point explanation of the testbench code:

1. The testbench module is declared using the `module` keyword: `module testbench();`

2. Registers and wires are declared to connect to the inputs and outputs of the full adder module:
   * reg A, B, Cin;` declares three registers `A`, `B`, and `Cin` to store input values.
   * wire Sum, Carry;` declares two wires `Sum` and `Carry` to connect to the output ports of the full adder.

3. The full adder module is instantiated within the testbench module:
   * full_adder FA(A, B, Cin, Sum, Carry);` instantiates the `full_adder` module and connects its input and output ports to the corresponding registers and wires.

4. Input values are applied to the registers using an `initial` block:
   * initial begin` marks the start of the initial block.
   * A = 0; B = 0; Cin = 0;` initializes the input registers `A`, `B`, and `Cin` with the value 0.
   * #5 A = 1;` after a delay of 5 simulation time units, the value of `A` is changed to 1.
   * #5 B = 1;` after another delay of 5 simulation time units, the value of `B` is changed to 1.
   * #5 Cin = 1;` after yet another delay of 5 simulation time units, the value of `Cin` is changed to 1.
   * #5 $finish;` after another delay of 5 simulation time units, the simulation is terminated using the `$finish` system task.

5. The `endmodule` statement marks the end of the testbench module.

### Waveform

![Screenshot 2023-05-01 212721](https://user-images.githubusercontent.com/92175857/235483771-2dec676f-d966-4482-b481-7c2e07fcc979.png)

### synthesis

![Screenshot 2023-05-01 212948](https://user-images.githubusercontent.com/92175857/235483918-14926942-2849-48e4-bbed-c0819167af41.png)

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

![Screenshot 2023-05-01 220714](https://user-images.githubusercontent.com/92175857/235558803-e7b9a42c-5155-4b53-bfe0-4de96f0fac5a.png)

  






  

   

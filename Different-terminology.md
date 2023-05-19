# ALGORITHM
* Describes the behavior of the chip.
* An algorithm is a step by step method of solving a problem.
* It is commonly used for data processing, calculation, and other related computer and mathematical operations

# PROCESSOR
* The architecture of the processor is first defined
* A processor is an integrated electronic circuit that performs the calculations that run a computer.
* A processor performs arithmetical, logical, input/output (I/O) and other basic instructions that are passed from an operating system (OS).

# CHIP FLOORPLAN
* The processor is mapped onto the chip surface by floorplanning
* Floor planning is among the most crucial steps in the design of a complex system-on-a-chip (SoC)
* It represents the tradeoffs between marketing objectives and the realities of silicon at the targeted process geometry

# FINITE STATE MACHINE (FSM)
* FSMs are structurally implemented with functional modules such as registers.
* A finite-state machine (FSM) or finite-state automaton (FSA), finite automaton, or simply a state machine, is a mathematical model of computation
* The FSM can change from one state to another in response to some external inputs

# REGISTER ALU
* Structurally implemented with the Functional module such as ALUs.
* An arithmetic logic unit (ALU) is a digital circuit used to perform arithmetic and logic operations.
* It represents the fundamental building block of the central processing unit (CPU) of a computer
* Modern CPUs contain very powerful and complex ALUs. Addition to ALUs, modern CPUs contains a control unit (CU).

# MODULE PLACEMENT 
* Modules are geometrically placed on to the chip surface using CAD Tools.
* In the placement problem, we are given a set of arbitrary rectangular modules (or cells/circuits/macros) of different height and width that should be placed dis-jointly on the chip surface.
* The placement problem asks to assign locations to the modules of a circuit such that these are within the available placement area and do not overlap

# MODULE DESCRIPTION
* Module Definition and Behavior.
* A module is one of a set of parts from which some circuit is made
* Each module is made separately, and the completed modules are then connected together to form the chip.

# LEAF CELL
* Individual modules are implemented with Leaf cells (Logic Gates).
* Leaf Cells could be standard cells from an ASIC library or memory or special macrocells
* These are the base cells that are used for further design/layout. Like you design the leaf cell first and then use multiple instances of it to create larger blocks

# CELL PLACEMENT
* Leaf cells can be placed using Cell placement & Routing program.
* It is the portion of the physical design flow that assigns exact locations for various circuit components within the chip’s core area 

# BOOLEAN EQUATION
* Boolean Description of Leaf cells.
* Boolean algebra is the branch of algebra in which the values of the variables are the truth values true and false, usually denoted 1 and 0 respectively.

# TRANSISTOR
* Transistor Level implementation of Boolean Equation.
* CMOS logic circuit implemented at the transistor level along with a design method for the implementation of CMOS combinational logic circuits

# MASK
* MASK is useful to fabricate ICs.
* Each Mask represents circuits/device parts on each layer of fabrication and to fabricate it on silicon we expose it to UV light.
* Proper alignment should be there between a wafer and mask then remove the unwanted area in that layer.
 
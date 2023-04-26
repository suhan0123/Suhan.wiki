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

The each branch of the Y represents a different level of abstraction. The behavioral domain is the highest level of abstraction, while the structural domain is at a lower level of abstraction, and the physical domain is the lowest level of abstraction. As we move from the behavioral domain to the physical domain, we are moving closer to the actual implementation of the design



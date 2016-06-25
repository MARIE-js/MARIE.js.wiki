MARIE ('Machine Architecture that is Really Intuitive and Easy') is a machine architecture and assembly language from The Essentials of Computer Organization and Architecture (Linda Null, Julia Lobur). The publisher provides a set of simulators for the machine, written in Java. 

In simple idea, the MARIE assembly language is based off a CPU in the von Neumann Diagram as shown below.

![von Neumann Diagram](https://marie-js.github.io/MARIE.js/images/diagrams/MARIE.png)

So in MARIE we have a series of registers. These registers are shown below:
- **AC** or Accumulator : intermediatte data is stored within the AC
- **PC** or Program Counter : as the name suggests it counts the current position of the code, each line has it's own address
- **MAR** or Memory Access Register , stores or fetches the 'data' at the given address
- **MBR** or Memory Buffer Register , stores the data when being transferred
- **IR** or Instruction Register
# Challenge No. 5

In this challenge we were to develop (or acquire) several Python workloads/scripts for a variety of applications and/or tasks which would then be compiled via Python bytecode, disassembled to view the instructions and counted, then analyzed to measure execution time and resource usage of the workload as well as the algorithmic structure and data dependencies to find potential parallelism. All Large Language Model (LLM) usage in this challenge was based off of Github Copilot which utilizes the architecture of GPT-4o.

The following workloads I tested/examined are:
1. A Reverse Polish Notation Calculator.
2. A Matrix Multiplication script.
3. A Quicksort script.

## Reverse Polish Notation Calculator

The first script I tested was a Reverse Polish Notation (RPN) calculator. Unlike how one would assume calculators would work, a RPN calculator allows someone to enter the parameters first than the operator, essentially calculations are listed as "3 4 +" which would be "3 + 7" traditionally. In my RPN Calculator Example, shown as RPNExample.py in the Challenge #5 folder, it has a list of expressions that it will calculate and print, as shown in Figure 1 below.

![Fig1](https://github.com/user-attachments/assets/df78bca3-ddf8-4e6f-83ac-a08e6319b85e)

Figure 1: Execution of RPNExample.py

Figure 2 below shows the disassembly of the bytecode for RPNExample.py

![Fig2a](https://github.com/user-attachments/assets/efb67f7a-1d7d-4867-89da-6a14b30376a1)
![Fig2b](https://github.com/user-attachments/assets/f3b60fca-8a9f-4b26-baa2-64843291fc3f)

Figure 2: Disassembly of RPNExample.py's bytecode.

Figure 3 shows the instruction count of RPNExample.py.

![Fig3](https://github.com/user-attachments/assets/67c0add9-c0f7-433c-b941-8f59bb182754)

Figure 3: Instruction count of RPNExample.py's disassembly.

 
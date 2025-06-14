# Overview
Week 7's challenge was to reevaluate and if applicable, scale back the project itself. In my analysis of the project, I have learned that I did not in fact need to scale back, but instead scale up as my software and hardware components were missing elements and needed to be tested. Since from Challenge #9 and Challenge #15, they left out elements I needed to fully test this as a chiplet. Challenge #21 was used to redefine the Python elements, and this week Challenge #23 was used to redefine and expand upon the Verilog elements and also put them through another iteration of OpenLane to determine their new maximum clock frequency, number of transistors, and power consumption.

## Improvements to the Verilog file
The new version of the verilog which handles the hardware portions of the warp_image and correct_errors module has extensive additions and improvements. In qr_hardware_accelerators_v2.v (refer to the file version in the OpenLane results folder) the signal arrays were flattened manually utilizing managed bus widths for the error_magnitude_flat function as compared to the indexed signal array format which was utilized in V1. This change was required in order for verilator and synthesis compatibility, since an array of vector I/O declarations isn't supported, and this also allows easier mapping to hardware ports and facilitates more predictable synthesis behavior.

There are intermediate signals (lambda_reg, omega_reg) that were renamed or registered to decouple computation from the input latching, in order to improve timing closure and allow a better pipeline potential. The V2 file reorganizes the signal flow from pipeline modules (bm_core, chien_search, forney_algorithm) into a more discrete stages. Generated blocks and array style module instantiations were manually removed, so each module is explicitly declared and connected. 

The error_magnitude_flat signal is exclusively now driven by the forney_algorithm module and eliminates the possibility of multi-driven signals since there were simultaneous assignments inside and outside the instantiated modules. 

The accelerator will in version 2 will instantiate:
- gf_mult to perform GF(256) multiplication using log/antilog tables.
- gf_inv to compute the inverse by subtracting a log value from 255 and mapping back.
- poly_eval to evaluate the omega and lambda polynomials at a provided point. 

Additionally from Version 1, Chien Search, Berlekamp-Massey, and Forney Algorithm modules were created and moved away from a more skeletal structure to a more functional one. 

## Results of Verilog Iteration #2
qr_hw_accelerators_v2.v was tested in a verilog simulation under the file qr_hw_accelerator_tbv2.v, in which during compiling it gave several minor errors which were attributed to signal declarations or unused ports, but there were no functional errors during the simulation.

The simulation produced the corrected output values that were placed from index 0 to 101, and and sequentially spanning from hexadecimal values 0x00 to 0x65, with a few intermediate values such as 0x0b and 0x35 intentionally injected or recovered so the module perform error correction accurately.

From Figure 1 below which shows the simulation output, all values appear to be monotonically increasing, and confirms the decoder successfully recovered byte-aligned payload values, validating proper polynomial evaluation, syndrome processing, and error location logic. 

![Results2A](https://github.com/user-attachments/assets/52efdadf-35a8-4d0e-bdc8-2e9328da1a96)

![Results2B](https://github.com/user-attachments/assets/3b2d9e2c-5b11-465a-86cf-eb185041bacb)

![Results2C](https://github.com/user-attachments/assets/d9f30e98-35c3-40ca-b06c-ecdacc18fa43)

![Results2D](https://github.com/user-attachments/assets/b123aa73-632c-425b-980d-0d6b4e44e577)

Figure 1: Verilog simulator results.

## OpenLane Iteration #2 Results
Figure 2 below shows the output of the flow from OpenLane2 of the second iteration of the Verilog design.

![EndResult1](https://github.com/user-attachments/assets/c116bed3-fc51-4dac-93d6-8bc87af3ebed)

![EndResult2](https://github.com/user-attachments/assets/3b411f87-0b5f-477c-8f35-ae8c58501bf6)

![EndResult3](https://github.com/user-attachments/assets/df7a5947-f262-4838-8dee-3069589f4f29)

Figure 2: Final Report of OpenLane2 design with iteration 2 of the HW design.

In the results of the flow, the Layout vs. Schematic (LVS) check passed successfully. This indicates that the synthesized netlist was faithfully mapped into layout, and the physical connectivity precisely matches the intended RTL description. Despite the increased structural complexity from additional modules and further expansion upon the current ones, no functional wiring errors or instance mismatches were introduced during placement and routing. The Design Rule Check (DRC) also passed with no violations. However, the Max Slew violations are primarily linked to how the expanded datapath modules increased both signal path lengths and capacitances. In particular: Modules such as read_codewords and unmask_data introduce additional control signals, grid address decoding, and nested iteration logic. The Reed-Solomon polynomial evaluation (gf256_poly_eval) and division units (gf256_div) contain combinational multipliers and feedback loops that create longer paths with increased signal capacitance. And the increased fanout and load on shared buses contributes to higher slew times, as the drivers are required to toggle larger capacitive loads within each clock cycle. The presence of violations across multiple PVT corners (fast-slow, nominal) indicates that both path length and driving strength are reaching limits where buffer insertion or clock pipelining would be beneficial.

Max Cap violations arise for similar reasons: 


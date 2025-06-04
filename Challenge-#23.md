# Overview
Week 7's challenge was to reevaluate and if applicable, scale back the project itself. In my analysis of the project, I have learned that I did not in fact need to scale back, but instead scale up as my software and hardware components were missing elements and needed to be test. Since from Challenge #9 and Challenge #15, they left out elements I needed to fully test this as a chiplet. Challenge #21 was used to redefine the python elements, and this week Challenge #23 was used to redefine and expand upon the Verilog elements and also put it through another iteration of OpenLane to determine its new maximum clock frequency, number of transistors, and power consumption.

## Improvements to the Verilog file
The new version of the verilog which handles the hardware portions of the warp_image and correct_errors module has extensive additions and improvements. In qr_hardware_accelerators_v2.v (refer to the file version in the OpenLane results folder) the signal arrays were flattened manually utilizing managed bus widths for the error_magnitude_flat function as compared to the indexed signal array format which was utilized in V1. The change was required in order for verilator and synthesis compatibility since an array of vector I/O declarations aren't supported, and this also allows easier mapping to hardware ports and facilitate more predictable synthesis behavior.

There are intermediate signals (lambda_reg, omega_reg) that were renamed or registered to decouple computation from the input latching, in order to improve timing closure and allow a better pipeline potential. The V2 file reorganizes the signal flow from pipeline modules (bm_core, chien_search, forney_algorithm) into a more discrete stages. Generate blocks and array style module instantiations were manually removed, so each module is explicitly declared and connected. 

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
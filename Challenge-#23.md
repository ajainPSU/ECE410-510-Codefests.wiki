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

Max Cap violations arise for similar reasons: The QR correction pipeline shares buses across multiple submodules (e.g., locator_fd, syndromes_fd, and output buses such as corrected_codewords). Combinational stages that feed multiple parallel units add fanout burden on shared data wires. These shared lines accumulate load capacitance that exceeds OpenLane's safe design margin at several corners. The problem seems to be amplified by Reed-Solomon's inherently parallel operations, where syndrome evaluations and locator updates access multiple memory cells simultaneously.

The antenna rule failures stem from the fact that multiple internal buses, address decoders, and syndrome storage blocks use long metal routes that feed large arrays of registers (reg [7:0] corrected_codewords [0:CODE_LEN-1]). Since the design lacks antenna diode protection on output nets, the violations are flagged. Now if I had more time I would spend more time trying to resolve the edge cases and antenna issue to make this flow an actual manufacturable design. In which I tried to resolve the antenna issue with using standard components which did alleviate part of the issue, but not fully, as seen below (config.json did not reflect this updated change when I uploaded it).

Additionally, I also didn't include the GDSII output since not much has changed except when viewing it there is an extreme layer of diodes which covers the full printout thus letting the user not being able to see what else is included on that level. Again, further revisions would be to fix the antenna issue and the warnings printed out by the flow.

  "run_antenna_check": true,
  "run_antenna_drc": true,
  "run_antenna_fix": true,
  "antenna_cell_name": "sky130_fd_sc_hd__diode_2",   // Standard diode cell
  "tap_cell_antenna_fix_strategy": 2,
  "run_openroad_antenna_check": true

## Metrics of Iteration 2
In the file "Metric Notes.txt" I calculated the maximum clock frequency, the power consumption, and the estimated number of transistors from the reports that were given from metrics.json, these were the following results:

* Maximum Clock Frequency: 1 / (setup_slack) = 1 / (13.2469e-9) ≈ 75.49 MHz

* Data Power Consumption:
power__internal__total":   0.006555 W
"power__switching__total": 0.005355 W
"power__leakage__total":   0.000000414 W
"power__total":            0.011911 W

Internal: 6.56 mW
Switching: 5.36 mW
Leakage: 0.0004 mW

* Number of Transistors:
The estimate was ~6 transistors per cell.
"design__instance__count__stdcell": 81518
Estimated Transistor Count = 81518 × 6 ≈ 489,108

* Throughput:
Throughput would be (1 byte/4 cycles) x Max Clock Frequency which is: (1 / 4) x (75.49 MHz) = 18.8725 MB/s

However if we were under the assumption of 1 symbol (8 bits) per clock cycle then throughput would be:
8 bits × 1 × 75.5e6 = 604 Mbps = 75.5 MB/s.

## Comparison between Iteration 1 and Iteration 2
* Maximum Clock Frequency:
Iteration 1: 57.23 MHz
Iteration 2: 75.49 MHz

Iteration 2 has a larger clock frequency by a difference of 18.26 MHz

* Throughput:
Iteration 1: 14.3 MB/s (114.46 Mbps)
Iteration 2: 18.8725 MB/s (604 Mbps)

Iteration 2 has more throughput by 4.5725 MB/s

## LLM Inquiries
The following figures were all the LLM inquiries made. Please note where GPT said "download this file" it is incorporated into the file qr_hw_accelerators_v2.v

![Inquiry1](https://github.com/user-attachments/assets/c086e41f-5d98-42c0-a64c-4635a8a59080)

Figure 3: First inquiry made to expand the hardware accelerators.

![Inquiry2](https://github.com/user-attachments/assets/e55761d4-24aa-41b7-ade7-fc28f46d979a)

![Inquiry2B](https://github.com/user-attachments/assets/e18afd92-c35a-4379-a2a9-546c4f28f6a7)

![Inquiry2C](https://github.com/user-attachments/assets/ac5ed20f-6946-4a96-a1b8-b3cbcbc15594)

Figure 4: Second inquiry made to expand the hardware accelerators.

![Inquiry3](https://github.com/user-attachments/assets/54140f92-c20f-47f7-90ce-b837689d4da4)

![Inquiry3B](https://github.com/user-attachments/assets/bb50b083-9d69-4f89-be9a-4592ce0dd412)

Figure 5: Third inquiry made to expand the hardware accelerators.

![Inquiry4](https://github.com/user-attachments/assets/39466b2a-00db-407e-8f5a-89d820908cc9)

![Inquiry4B](https://github.com/user-attachments/assets/9612d0bc-a36c-45ba-9b54-27f1f1f3b252)

![Inquiry4C](https://github.com/user-attachments/assets/cf8670e4-0997-40b8-a3d4-9eb61afd87fc)

Figure 6: Fourth inquiry made to expand the hardware accelerators.

![Inquiry5](https://github.com/user-attachments/assets/3905c245-5b3d-4270-a017-95fc6e0c499c)

Figure 7: Fifth inquiry made to expand the hardware accelerators.

![Inquiry6](https://github.com/user-attachments/assets/2d08b84c-7060-45eb-aa1f-b846c5da5d91)

Figure 8: Sixth inquiry made to expand the hardware accelerators.

![Inquiry7](https://github.com/user-attachments/assets/f45eeca5-9ddc-4501-8854-4b53ffac58bf)

Figure 9: Seventh inquiry made to expand the hardware accelerators.

![Inquiry8](https://github.com/user-attachments/assets/7acf840f-3703-4a36-92ec-568068d36ef3)

![Inquiry8B](https://github.com/user-attachments/assets/0725c6d1-7fd4-4215-aeb1-f561178b447e)

![Inquiry8C](https://github.com/user-attachments/assets/ae8efb7d-2632-4082-aa42-6885f109652c)

Figure 10: Eighth inquiry made to expand the hardware accelerators.

![Inquiry9](https://github.com/user-attachments/assets/b6b577f6-06b6-4501-b86b-e7e681fe3f6e)

![Inquiry9B](https://github.com/user-attachments/assets/4c6af387-98e7-4a1e-86c2-4ab7ba8a4aa0)

Figure 11: Ninth inquiry made to expand the hardware accelerators.

![Inquiry10](https://github.com/user-attachments/assets/f3082ee9-7019-42b5-93cc-8078f0e12ac1)

Figure 12: Tenth inquiry made to expand the hardware accelerators.

![Inquiry11](https://github.com/user-attachments/assets/ea98f981-5533-4a79-b5f3-db3daf4cedee)

Figure 13: Eleventh inquiry made to expand the hardware accelerators.

![Inquiry12](https://github.com/user-attachments/assets/c1bddfb0-6f9e-44d3-b465-b4ad854f1083)

Figure 14: Twelfth inquiry made to expand the hardware accelerators.

![Inquiry13](https://github.com/user-attachments/assets/08b77ed4-7833-4cd6-8623-5bf806ceb1e9)

![Inquiry13B](https://github.com/user-attachments/assets/b2d6c3dc-e9f1-4f8c-9943-78a6709fc6f3)

![Inquiry13C](https://github.com/user-attachments/assets/9ebed259-4ebb-448c-aeeb-7c4841f730c9)

Figure 15: Thirteenth inquiry made to expand the hardware accelerators.

![Inquiry14](https://github.com/user-attachments/assets/aa99d42b-d0b9-4a4f-90f8-a3517f409cf3)

![Inquiry14B](https://github.com/user-attachments/assets/2f5cf601-46a2-4017-bc13-6de2534958a9)

![Inquiry14C](https://github.com/user-attachments/assets/c62a4328-9cec-4af0-9c76-0f67e2bbbbed)

![Inquiry14D](https://github.com/user-attachments/assets/b752ed89-7271-47c3-8828-502584368954)

Figure 16: Fourteenth inquiry made to expand the hardware accelerators.

![Inquiry15](https://github.com/user-attachments/assets/5e9f60c2-4261-4399-a4af-f358b759a9a7)

Figure 17: Fifteenth inquiry to expand the hardware accelerators.

![Inquiry16](https://github.com/user-attachments/assets/85646055-879d-4c71-b080-6797db7425d2)

Figure 18: Sixteenth inquiry to expand the hardware accelerators.
























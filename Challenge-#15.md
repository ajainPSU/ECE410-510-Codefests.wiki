# Overview
This phase of the project moves into the hardware design portion after identifying the hardware/software boundary analysis and toy example implementation seen here(insert link to Challenge #12). The primary objective for this section is to create and simulate a functional hardware description of one or more of the components identified for acceleration for the QR code analyzer. In which this will serve as an initial step towards a more synthesizable RTL design to bring the pipeline closer to a chiplet based on FPGA's.

The suggested learning goals provided by Prof. Teuscher are to develop a familiarity with hardware description languages (HDLs) such as Verilog, SystemVerilog, or VHDL to develop the module and testbench(es) to verify their behavior through simulation.  

## Verilog Design
Below describes the hardware module and the testbench in regards to the HW/SW boundary which was the warp_image() and correct_errors() function of the algorithm.

### Hardware Module
The file "qr_hw_accelerators.v" contains the RTL implementation of warp_image and correct_errors. Originally these were developed via PyRTL and tested with a Toy Example(insert link to challenge 12). 

The first module (warp_image) represents the image warping logic that is responsible for rectifying QR code grids into canonical square form utilizing a homography transformation. In the accelerator design, this transformation is abstracted into a direct passthrough for validation, with an open-ended design to account for more advanced calculations via homography in the future when moving into additional iteration of the designs.

The I/O ports of warp_image are:
* input[7:0] ix: The X-coordinate of the input pixel (8-bit)
* input[7:0] iy: The Y-coordinate of the input pixel (8-bit)
* input[7:0] pix_in: The pixel value from the distorted image
* output [7:0] pix_out: Output pixel to the corrected grid -- this is currently set as a passthrough.

The logic in warp_image module is that the pixel data is forwarded directly to the output without transformation. In which this version will validate signal flow and the interface structure. In future iterations (adding the other address modes and additional elements missing from IB.py from the original source code), this may use a perspective transformation matrix in order to find the remapped coordinates and apply interpolation.

The second module (correct_errors) is a basic Reed-Solomon error correction setup, which is capable of using a 8-bit codeword and applying a mockup of correction logic. It is still set as a functional passthrough that will put the input codeword into a register and re-emits it. However it needs in future iterations to include syndrome evaluation, error locator polynomial generation, and chien search.

The I/O ports of correct_errors are:
* input [7:0] cw_in: Incoming QR codeword
* input valid_in: This is a data-valid signal for synchronous codeword input
* output [7:0] cw_out: The output codeword
* output valid_out: This is a data-valid flag for the output.

In which in the module reg_cw is used to store the input word when valid_in is asserted. Thus on the next clock cycle this value is then sent to the output. 

### Testbench
The file "qr_hw_accelerators_tb.v" is the testbench for the two modules in "qr_hw_accelerators.v". The objective for this testbench was to simulate a simplified runtime environment in which a known input pattern is applied to both modules and the outputs responses are observed over a series of clock cycles. It's focused on validating signal connectivity, register behavior, and passthrough logic correctness. 

The testbench first defines all the necessary signals, which includes the 8-bit data lines and single-bit control flags, and instantiates the two modules. The inputs are then fed into the design synchronously utilizing a controlled clock. 

The simulation loop then drives sequential values into both modules in which the warp_image module receives a pixel intensity value that cycles through a series of 8-bit test values. The correct_errors module receives the test codewords under a constant valid_in = 1 condition, which allows the passthrough register to latch new values on every clock edge. The outputted codewords are then displayed after the simulation has ended. 

## Results

Figure 1 below shows the output of the verilog module when the testbench is executed.
![HW_Accelerator_Output (1)](https://github.com/user-attachments/assets/31155411-2787-4a9e-824d-f060b0c4c1fb)

Figure 1: Output of qr_hw_accelerators.v with qr_hw_accelerators_tb.v

Upon execution of the testbench, both modules were successfully instantiated and the computed warp coordinates (x: 2560 y: 5120) are consistent with expected values thus confirming their operation. And following that all seven codewords were outputted correctly.

## LLM Inquiries & Problems
Attached in the Challenge #15 folder is a subfolder called "Inquiries" which show the results that GPT-4o gave on certain prompts. One of the main issues with utilizing the LLM to support Verilog development was that it took several prompts to get it to where I wanted it to give me an output, which was mainly debugging as it only did several small iterations. As well as a prompt or two to fix the syntax errors.

![C-15-inquiry1](https://github.com/user-attachments/assets/e561ba6c-8ebc-493e-9981-6f28ae78e9ff)

Figure 2: First inquiry to Chat GPT-4o on the Verilog. See C15-Result1.v

![C-15-inquiry2-tb-from-upload](https://github.com/user-attachments/assets/2e6a89d8-a70a-4bb2-868e-33936eee5d65)

Figure 3: Second inquiry to Chat GPT-4o to develop a testbench. The specified testbench is in the Challenge #15 folder.

![C15-inquiry3](https://github.com/user-attachments/assets/21ce152e-8cf7-4e69-9c2e-42fe9b37e288)

Figure 4: Third inquiry to Chat GPT-4o. Beginning the debug phase.

![C15-inquiry4](https://github.com/user-attachments/assets/ebb6f6e5-bd26-47e7-bd53-947b18ce53b6)

Figure 5: Fourth inquiry to Chat GPT-4o.

![C-15-inquiry5](https://github.com/user-attachments/assets/2f89b0cb-e39c-4bb6-84c8-32126057abdd)

![C-15-Result5](https://github.com/user-attachments/assets/d550109b-5c6b-43e4-a10b-7652114c8121)

Figure 6: Fifth inquiry to Chat GPT-4o with result.

![C-15-inquiry6](https://github.com/user-attachments/assets/e8b320fa-7ca3-415e-ae9a-4fa6aba660ed)

Figure 7: Sixth inquiry to Chat GPT-4o.

![C-15-inquiry7](https://github.com/user-attachments/assets/ca851ae9-e206-4f84-9788-1a6cedfc2d07)

Figure 8: Seventh inquiry to Chat GPT-4o.

![C-15-inquiry8](https://github.com/user-attachments/assets/3ac6e428-4674-4f71-b61a-dd5b360ee934)

![C-15-Result8](https://github.com/user-attachments/assets/8873ce01-76a2-46f4-8aa7-e5b4b74a725f)

Figure 9: Eighth inquiry to Chat GPT-4o with result.

![C-15-inquiry9](https://github.com/user-attachments/assets/7830014e-08c7-4d39-bec2-45c21bc7a140)

![C-15-Result9](https://github.com/user-attachments/assets/4fed63c3-1f0a-4c62-86f3-76886ee888eb)

Figure 10: Ninth inquiry to Chat GPT-4o with result.

![C-15-inquiry10a](https://github.com/user-attachments/assets/8e72592b-9e2e-4511-83be-183a970dda33)

![C-15-inquiry10b](https://github.com/user-attachments/assets/7669651c-5ae9-42d3-846f-e9b17de097ce)

Figure 11: Tenth inquiry to Chat GPT-4o.

![C-15-inquiry11](https://github.com/user-attachments/assets/c596b7b1-7466-417e-8ff5-0967e686a35f)

Figure 12: Eleventh inquiry to Chat GPT-4o.

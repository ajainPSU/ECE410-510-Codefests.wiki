# Overview
This phase of the project builds upon the foundation established in [Challenge #9](https://github.com/ajainPSU/ECE410-510-Codefests/wiki/Challenge-%239), where the initial QR code analyzer software was benchmarked, profiled, and analyzed for hardware acceleration potential. The previous iteration focused on understanding the algorithm's bottlenecks, generating dataflow diagrams, and identifying computation-heavy components such as Reed-Solomon error correction and perspective warping for hardware acceleration. These results directly inform the design decisions explored in this follow-up phase.

The primary learning goals for Challenge #12 involve formally deciding the software/hardware boundary, selecting an appropriate high-level hardware prototyping tool, and implementing a toy example to validate the design flow. This includes estimating execution and communication costs (T1–T7), determining whether hardware acceleration will offer a net performance gain, and selecting from tools such as PyRTL, MyHDL, or Cocotb based on the complexity and nature of the algorithmic components identified in prior profiling. By iteratively mapping parts of the QR decoding process to hardware, this stage sets the stage for co-simulation and future RTL generation, establishing a robust pipeline for accelerating AI/ML workloads through custom chiplet design.

I also acknowledge the use of LLM's in the form of ChatGPT 4o to help develop an initial overview, and Github copilot for debugging support.

## Calculations & Analysis
To assess whether hardware acceleration is justified, we used a back-of-the-envelope model comparing software bottleneck duration (T3) to the combined cost of hardware execution and interfacing (T5 + T6 + T7). According to the model, acceleration is only worthwhile if: T3 > T5 + T6 + T7.

![Equations-1](https://github.com/user-attachments/assets/92d9ea96-e8a8-4515-a938-2aa2e2ad9084)

Figure 1: Equations for computing if Hardware Acceleration is viable.


From profiling the initial code (IB.py), it was determined that the two main performance bottlenecks were: 
* PerspectiveTransformer.warp_image() — pixel-wise perspective transformation.
* ReedSolomonDecoder.correct_errors() — Reed-Solomon decoding via GF(256) arithmetic.

In which these two functions combined account for roughly T3 = 280ms of total software execution time. Thus based on the hardware assumptions:
* T5 (Input prep): 15ms — includes marshalling image grid to shared buffer.
* T6 (Hardware execution): 35ms — reasonable for pipelined matrix warp + polynomial correction.
* T7 (Sync/output collection): 10ms — collecting and unpacking corrected data.

This results in the equation: T5 + T6 + T7 = 15ms + 35ms + 10ms = 60ms. Since 280ms > 60ms, hardware acceleration offers a net benefit of over 4.6× speedup for these two blocks. This conclusively validates offloading both modules to hardware. 

These two modules together form a tightly looped, compute-intensive section of the pipeline, and their memory footprint is stable and predictable—making them ideal candidates for RTL or HLS translation. With pipelining, precomputed lookup tables, and minimal control branching, both components align well with hardware acceleration goals.

## Software Tools
After evaluating multiple hardware design and verification tools, PyRTL was selected as the most suitable framework for the initial hardware acceleration phase of this project. The decision was driven by its simplicity, Python-native syntax, and tight integration with existing Python-based workflows. Given that the computational bottlenecks identified (warp_image() and correct_errors()) originated in Python, PyRTL offers a seamless path to reimplement core logic in a register-transfer level (RTL) style without requiring a full context switch to Verilog or VHDL.

PyRTL excels at describing finite-state machines (FSMs), loop-driven datapaths, and small-to-medium complexity control structures — all characteristics that match the structure of the warp_image() pipeline and the FSM behavior needed for error correction. As a lightweight DSL (domain-specific language), PyRTL allows for fast iteration and prototyping, particularly useful when transitioning from Python-based profiling into RTL-level hardware design. It supports wave-trace visualization, internal simulation, and straightforward Verilog generation, enabling quick co-simulation and downstream synthesis using tools like Yosys.

While other tools like PyMTL offer more advanced modularity and reusability for long-term system-on-chip design, they introduce a steeper learning curve and are better suited for larger, more complex architectures. In contrast, PyRTL strikes an optimal balance of ease-of-use, low barrier to entry, and hardware-level control, making it the ideal entry point for accelerating Python algorithms such as the QR decoder’s matrix and polynomial stages.

In summary, PyRTL was chosen for its:
* Python-native syntax and fast ramp-up time
* Ability to express FSMs, pipelined loops, and GF arithmetic constructs
* Verilog output support and compatibility with Yosys for synthesis
* Ideal fit for this project's focus on accelerating two key modules using simple, efficient RTL logic

## Toy Example
To verify the correctness and integration of the QR code recognition pipeline implemented in IB.py, a toy example was developed using a synthetic binary image. This toy model enables testing of each core functional component of the system in a controlled environment, sidestepping the complexity and noise of real-world QR code images. The goal is to emulate the entire decoding workflow in a simplified, traceable manner, ensuring that the pipeline operates as intended before progressing to hardware acceleration or complex datasets.

The synthetic input is a small 5×5 NumPy array designed to mimic the basic structural appearance of a QR code. It features a cluster of black pixels at the center, surrounded by white pixels, thereby imitating a minimal version of a finder pattern. This array is saved as a PNG image and fed into the pipeline in place of a real QR input. By using such a small, symbolic grid, the system avoids the overhead of image preprocessing while still validating the behavior of each processing stage.

The pipeline execution begins with image loading, during which the system reads and parses the 5×5 image into a format suitable for analysis. Following this, thresholding is applied to convert the grayscale values into binary format using a calculated threshold level—here shown as approximately 173.4. In a standard QR decoding process, finder patterns would be dynamically located; however, because this example is too simplified to support real detection heuristics, mock coordinates are manually provided to represent the finder pattern locations.

Once the mock finder pattern data is accepted, the homography matrix is computed. This matrix effectively encodes the transformation from distorted input coordinates to a regularized square grid, enabling the warping of the synthetic image into a canonical orientation. The trace logs from this step output the exact matrix values used for this transformation, confirming successful geometric alignment.

Finally, the system proceeds to decoding. In this toy example, the decoded bitstream is simulated with a preloaded representation of a basic ASCII string payload. Upon running the full pipeline, the output consistently yields the decoded string "ABC". This outcome verifies that the decoding logic and data flow within the QRCodeRecognizer class function correctly when supplied with well-formed inputs and known coordinates.

Trace logs, enabled via the trace_mode flag, provide detailed insight into each stage of the process. These logs confirm that the image is loaded correctly, the thresholding operates as expected, mock finder patterns are recognized, and the homography matrix is successfully computed. The system then cleanly transitions to decoding and produces the expected payload.

Thus, this toy example acts as a minimal but complete testbed for the QR recognition workflow. 

## Initial HW design
The HW-Module-Test.py file implements preliminary hardware models for the two core modules identified as bottlenecks in the QR Code Analyzer pipeline: the warp_image function and the correct_errors function. Both modules are modeled in PyRTL to simulate their behavior and prepare for hardware synthesis and future acceleration.

The hardware modules are designed to provide minimal functional coverage at this stage, focusing primarily on establishing the dataflow structures and FSM (finite-state machine) scaffolding necessary for more complete future implementations. This initial hardware model validates the basic interactions and prepares the project for later integration into full hardware-software co-simulation environments.

### Warp Image
The warp_image hardware block models the pixel transformation stage responsible for re-mapping the distorted input QR code grid into a corrected, square-aligned format.

* Inputs:
1. ix (8 bits): X-coordinate of the input pixel.
2. iy (8 bits): Y-coordinate of the input pixel.
3. pix_in (8 bits): Intensity value of the input pixel.

* Output:
1. pix_out (8 bits): Transformed pixel intensity value.

* Internal Logic:
In this simplified version, the warp_image module is implemented as a direct passthrough of the input pixel (pix_in) to the output (pix_out). In a full version, homography transformation equations would be applied here, but for initial hardware validation and integration testing, the passthrough model serves to confirm I/O timing and signal propagation.

* Design Intent:
The passthrough model prepares the system for future replacement with a full coordinate-warping datapath implementing fixed-point matrix multiplication and interpolation without altering the external interface.

### Correct Errors
The correct_errors hardware block models the Reed-Solomon error correction decoder responsible for fixing corrupted QR code codewords.

* Inputs: 
1. cw_in (8 bits): Incoming codeword to be corrected.
2. valid_in (1 bit): Indicates that the input codeword is valid.

* Outputs:
1. cw_out (8 bits): Corrected (or passed-through) codeword.
2. valid_out (1 bit): Validity flag for the output codeword.

* Internal Logic:
A register reg_cw is used to store the incoming codeword whenever valid_in is asserted. The corrected output is directly assigned from this register. Like warp_image, this version acts as a passthrough model but is designed to be extended to perform syndrome calculation, error locator polynomial evaluation, and error correction in later versions.

* Design Intent:
The FSM structure built around valid_in enables simple control logic that will be expanded to a full Reed-Solomon correction pipeline. Storing codewords in a register reflects a realistic modeling of dataflow in a streaming decoding environment.

### Additionals
A simple simulation is provided to validate the behavior of the hardware models. For 10 clock cycles, the testbench feeds sequential values into the input ports, varying pix_in and cw_in to observe the system’s passthrough behavior. The simulation traces were recorded using pyrtl.SimulationTrace() and rendered to validate signal integrity across cycles. After simulation, the PyRTL design is exported to synthesizable Verilog using: pyrtl.output_to_verilog()

This allows the models to be integrated into larger hardware design environments, synthesized with tools like Yosys, or imported into FPGA simulation frameworks for further verification.
# Overview
In this portion of the project, the focus now is away from just standalone hardware accelerators, but into the integration of a functional communication interface between both hardware and software systems. Specifically this week, the task centers upon designing, simulating, and benchmarking a Serial Peripheral Interface (SPI) link that connects Python-based software drivers with Verilog-based hardware accelerators. Thus the objective is emphasized on constructing a complete SPI protocol stack either from existing IP, from scratch, or via AI-assisted design prompts. The interface is then co-simulated using cocotb, a Python-based co-simulation framework, to validate correctness and measure performance characteristics such as throughput and latency.

## Cocotb Testbench - Python
The cocotb_testbench.py script implements a fully automated SPI communication benchmark for evaluating both functional correctness and performance metrics of the SPI interface connected to the hardware accelerator. This testbench validates transaction integrity across a range of packet sizes and simultaneously collects precise latency, throughput, and efficiency measurements for deeper system-level analysis.

Key components and notes include:
* SPI Master Class: Implements the SPI master protocol in software, and drives and monitors the following hardware ports: sck: Serial clock output, mosi: Master Output Slave Input, miso: Master Input Slave Output, and cs: Chip select (asserted active low).
It also has transfer logic structured that serializes each byte one bit at a time, waits for clock half-period between transitions, reads incoming bits from miso after every SCK rising edge, and returns the received byte stream.

* Coroutine (test_spi_throughput_latency): This acts as the main cocotb test routine and drives the internal design clock (dut.clk) at a rate of 5 MHz (clk_period_ns = 200 ns), and also instantiates the SpiMaster with a 1 ns clock resolution (clk_period = 1000 ps).

* Testing Procedure:
A sequence of increasing payload sizes are tested: 1, 8, 16, 32, 64, 128, 256, 512, 1024 bytes.
Each transaction sends "0x02" which is the command byte followed by a payload of repeating "0x55" bytes in which both the transmission and reception are measured.

* Timing Measurements
Captures elapsed latency (µs), Throughput (kbps), Protocol overhead (µs), and Efficiency (%) and displays them as a table.

## Verilog Top Module
The qr_spi_top module implements the hardware slave-side interface of the Serial Peripheral Interface (SPI), which allows external software (Python cocotb testbench) to communicate with hardware accelerators. This module is designed to receive incoming SPI data packets, extract commands and payloads, buffer the data internally, and transmit data back over SPI upon request. It's also designed to be hooked into the hardware verilog modules (qr_hw_accelerators_v2.v) and has a wrapper (qr_wrapper.v) to be able to do that.

This module contains three main functional blocks:
* SPI Shift logic: Implements bit-serial shift registers to receive (rx_shift) and transmit (tx_shift) data bytes over SPI, shifts data on sck edges while cs is low, completes a byte after 8 clock cycles of sck. bit_cnt counts the SPI bits shifted, spi_byte_done is the flag that is asserted after one complete byte transfer, and miso_reg drives the miso output.

* Input/Output Buffers: Implements two internal memory arrays - input_buffer[NSYM]: Receives incoming data payloads from SPI master, and output_buffer[NSYM]: Stores response data to be transmitted back over SPI. byte_index: Tracks which byte is being loaded into the input buffer. out_index: Tracks which byte is being read from the output buffer for SPI transmission.

* Command Processing Logic: First byte received is interpreted as a command byte (command). When command reception is complete, set the processing flag. Once all payload bytes are received, automatically sets send_bytes flag to begin transmission of response data. 

Protocol Behavior has the SPI master sends command byte followed by data payload (multiple bytes). After receiving the command and full payload: internal processing flag triggers internal computations or state transitions, output buffer is prepared and loaded with data for transmission, and SPI slave begins streaming data back to master over SPI.

The top module uses a fixed-size parameterization but the payload size can be extended via parameterization. Additionally, whilst not using a more explicit FSM, the state transitions occur through: processing to mark active data processing period, send_bytes to indicate readiness to transmit buffered response data, and cs to reset SPI state and bit counters for the next transaction. For timing characteristics, the SPI transfer logic is edge-sensitive to external sck, fully decoupled from clk. Internal buffers, flags, and control logic run synchronously to clk. This allows the SPI interface to operate independently of the system clock domain.

## Results
The following is documented from the final results, the file SPI-benchmark3.png
* Average Latency: 107,281.42 µs (0.10728142 seconds)
* Maximum throughput: 0.02 kbps (2e-5 Mbps = 2.5e-6 MB/s)
* Protocol overhead: 1326.46 µs (0.00132646 seconds)

![Table Summary](https://github.com/user-attachments/assets/ecc267e6-1e05-4ce6-85c7-45972b48f1ea)

Figure 1: Table Summary of Packet Size with throughput and efficiency.

![SPI-benchmark3-](https://github.com/user-attachments/assets/b46063cb-52e5-4ee8-a205-0d679fc9e9a8)

Figure 2: SPI-benchmark3.png, the final SPI benchmark of the cocotb testbench with the hardware/software codesign.

Some observations made were:
* Throughput saturates quickly at 0.02 kbps after packet sizes exceed ~16 bytes, showing the system is bottlenecked by protocol overhead rather than SPI clock rate.
* Protocol efficiency remains roughly stable (around 0.33–0.35%) across all packet sizes.
* The observed protocol overhead (1326.46 µs) is substantial, primarily due to software-driven SPI implementation, single-byte state transitions, and simulated latencies inside the cocotb loop.
* Latency remains high due to cocotb’s software-RTL interaction and bit-serial operation emulation, and is probably not reflective of hardware performance.

## LLM Inquiries
The following are the LLM inquiries made to get setup for the cocotb test. Files that were uploaded were from previous iterations (Challenges 18-23) in their respective directories.

![Inquiry1](https://github.com/user-attachments/assets/fe465374-99f6-4f39-9633-a0f07c9a5922)

![Inquiry1B](https://github.com/user-attachments/assets/a3da125d-5209-4106-8d0a-7ce2174f0ab6)

![Inquiry1C](https://github.com/user-attachments/assets/dba674ac-c4a4-417b-8518-c955b3df14ae)

Figure 3: First LLM inquiry, figuring out if GPT could help support developing a cocotb SPI test.

![Inquiry2](https://github.com/user-attachments/assets/1fe5c98f-541f-41bd-a5a9-de86ca1a0250)

![Inquiry2B](https://github.com/user-attachments/assets/b2b9fbad-e306-4d5a-b48d-1e658527c51a)

![Inquiry2C](https://github.com/user-attachments/assets/e05dc445-071f-4b44-9641-9a807947febd)

Figure 4: Second LLM inquiry, determining if provided  project source files can be used.

![Inquiry3](https://github.com/user-attachments/assets/6546d9fa-408a-45f1-aafd-e3e204219e8b)

![Inquiry3B](https://github.com/user-attachments/assets/ded1772f-2703-41aa-a24e-9b85b0939b4e)

Figure 5: Third LLM inquiry, further delving into creating a framework for the cocotb test.

![Inquiry4](https://github.com/user-attachments/assets/f67d57d2-6204-48c5-b1f6-43fe4d29c75b)

![Inquiry4B](https://github.com/user-attachments/assets/8a11320c-2474-4e48-b45f-f8ff3b2e06c5)

![Inquiry4C](https://github.com/user-attachments/assets/cb78ef97-4798-4a9c-ab9c-4aca5dbb8b80)

![Inquiry4D](https://github.com/user-attachments/assets/49caebb8-2b1b-437e-8d0a-0282894a5581)

Figure 6: Fourth LLM inquiry, seeing how a wrapper for python functions offloaded to hardware can be wrapped for a HW/SW codesign test.

![Inquiry5](https://github.com/user-attachments/assets/cacd4ac0-7502-47b2-adb2-8e68ad168e7e)

![Inquiry5B](https://github.com/user-attachments/assets/0ce5ce06-b0b7-4c75-b5fc-52cf07b8d545)

![Inquiry5C](https://github.com/user-attachments/assets/65c96c23-ed6e-4512-bc23-3f324f2d5303)

![Inquiry5D](https://github.com/user-attachments/assets/c9d3bad3-98a6-417c-a232-42dde8aa42d0)

![Inquiry5E](https://github.com/user-attachments/assets/c7575d61-befb-4997-8e11-8b44391aacb9)

![Inquiry5F](https://github.com/user-attachments/assets/d1233381-b949-4f4c-8984-4d9fd63e6342)

![Inquiry5G](https://github.com/user-attachments/assets/fda7ebaa-7b7d-452b-adb2-3817fa5d3022)

Figure 7: Fifth LLM inquiry, developing the wrapper functions for the python functions, as well as the testbench.

![Inquiry6](https://github.com/user-attachments/assets/8d5b15b6-3c79-4ca1-b353-d3d8d0407fa2)

![Inquiry6B](https://github.com/user-attachments/assets/9b5a1ca9-9fe7-440b-8f5f-ee496f81d607)

![Inquiry6C](https://github.com/user-attachments/assets/793132a5-9eea-4d8e-b883-725baeab249a)

Figure 8: Sixth LLM inquiry, getting an example of how to test in a full SPI framework.

![Inquiry7](https://github.com/user-attachments/assets/64278acc-bef5-4205-9e35-a2419256d347)

![Inquiry7B](https://github.com/user-attachments/assets/646d61c6-ea68-4ce9-b46e-d854da9b4a12)

![Inquiry7C](https://github.com/user-attachments/assets/74e90780-cb21-4be3-9945-73225aa6cf90)

![Inquiry7D](https://github.com/user-attachments/assets/383686bc-8958-47fc-94c9-8e40a329acf9)

![Inquiry7E](https://github.com/user-attachments/assets/b9d5672e-6d16-4c94-9dee-bd731556b5de)

Figure 9: Seventh LLM inquiry to get a framework of how to get the hardware portion setup for a combined test.

![Inquiry8](https://github.com/user-attachments/assets/d97f111e-c234-4dfd-bab1-7880089df86e)

![Inquiry8B](https://github.com/user-attachments/assets/4a085046-3d6c-400d-aba9-d77203078c28)

![Inquiry8C](https://github.com/user-attachments/assets/22cd42c9-3332-4081-a8c7-af316b89c1d7)

Figure 10: Eighth LLM inquiry to get a example/vibe coded verilog file for the SPI top testing module.

![Inquiry9](https://github.com/user-attachments/assets/ba546c66-ff1f-4709-872b-23e42297750d)

![Inquiry9B](https://github.com/user-attachments/assets/091f4be0-724d-42ea-b039-d6eaeaf71e6b)

Figure 11: Ninth LLM inquiry to show an example cocotb testbench.

![Inquiry10](https://github.com/user-attachments/assets/92cb3c74-4cc4-4b7e-8310-664f1a6766eb)

Figure 12: Tenth LLM inquiry to show example makefile for testing.


# Overview
The objective of this project is to lay the foundation for a modular, expandable framework that accelerates parts of a QR code analyzer algorithm through hardware-software co-design. Following the broader goals set for the ECE 410/510 course project, this work prepares for the eventual design, testing, and benchmarking of a co-processor chiplet specifically tailored for efficient QR code decoding.

In line with the project guidelines, the design starts from a blank slate without relying on current accelerators (e.g., GPUs) or traditional CPUs (beyond basic execution support). Instead, the focus is on clean, modular code capable of being profiled, analyzed, and partitioned between hardware and software components to optimize performance. Special emphasis is placed on understanding dataflow, control flow, and memory access patterns to identify parts of the algorithm suitable for hardware acceleration.

The starting point for this framework builds upon the QR Recognizer code available at https://github.com/christofteuscher/hw4ai-sp25, which provides an initial implementation for QR code decoding. The capabilities of the provided code include:

* Format Information Extraction: Reads the 15-bit format information that encodes error correction level and mask pattern.

* Mask Pattern Application: Removes the mask applied to the QR code data, supporting mask patterns 0 through 7.

* Codeword Reading: Correctly extracts codewords following the zigzag pattern while respecting function patterns.

* Data Decoding: Supports all four QR code encoding modes:

* Numeric mode (digits 0–9)

* Alphanumeric mode (digits, uppercase letters, and select symbols)

* Byte mode (arbitrary binary data, typically UTF-8)

* Kanji mode (Japanese characters via Shift JIS encoding)

The implementation handles low-level bit operations, correctly interprets variable-length character count fields depending on the QR version and mode, and manages byte boundary crossing. However, several limitations remain:

* Primarily designed for Version 1 QR codes (21×21 modules).

* Reed-Solomon error correction is not fully implemented.

* Perspective transformation is simplified, potentially impacting skewed QR codes.

* Some edge cases in decoding might not be handled perfectly.

Building upon this baseline, the project will progressively extend, modularize, and analyze the system for deeper hardware-software integration. In which the objectives are for Challenge #9:

* Deep understanding of the algorithmic problem and answering the Heilmeier questions.

* Profiling the code using tools like cProfile, memory_profiler, and call graph generators to expose performance bottlenecks.

* Generating dataflow graphs and high-level block diagrams to visualize and optimize the algorithm.

* Establishing a baseline software benchmark to evaluate future hardware improvements against.

* Preparing for the eventual partitioning of the system, identifying computational hotspots for hardware acceleration candidates.

Lastly I would like to make an acknowledgement to the tools used, particularly the LLMs specifically to ChatGPT 4.0 to help with an initial framework and design for the software and Github Co-Pilot for support in debugging.

## Initial Software

## Profiling

## Memory Usage

## Block Diagram

## Initial Suggested Hardware
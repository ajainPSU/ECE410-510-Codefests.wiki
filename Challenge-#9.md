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
The initial software framework was developed as an extension to the baseline QR code recognizer provided in the course repository. Building upon the foundational capabilities, this version introduces critical enhancements aimed at extending functionality, improving accuracy, and preparing the codebase for future hardware-accelerated optimization. This file can be found in the Challenge #9 folder and designated as "IB.py"

Compared to the original implementation, the following major additions and improvements have been made:

* Reed-Solomon Error Correction Support
A complete Reed-Solomon decoder was implemented, based on GF(256) arithmetic. The decoder calculates syndromes, detects errors, and attempts to correct erroneous codewords, significantly improving the reliability of decoded data even in the presence of minor image distortions or noise. This prepares the project for full QR code standard compliance, which requires error correction.

* Real Perspective Transformation
A perspective correction module was developed using explicit homography matrix computation and warping. This replaces the simplified transformations from the original framework, allowing the system to properly handle skewed or rotated QR codes. This significantly enhances the robustness of grid extraction under non-ideal image conditions.

* Support for Higher QR Versions
The extraction logic was rewritten to generalize for higher QR code versions (beyond just Version 1). The grid sampling now dynamically adapts based on the specified version number, paving the way for decoding larger QR codes with more embedded data.

* Hardware-Oriented Preparation
Throughout the code, trace points were embedded to log dataflow events (self.trace(label, data)) whenever key operations occur. This explicit trace infrastructure prepares the codebase for profiling, memory analysis, and eventual hardware/software partitioning. It enables tracking internal states and computational steps, facilitating later acceleration decisions and dataflow graph generation.

### Main Components of the Code include: 
* GF256 Class
Implements Galois Field arithmetic necessary for Reed-Solomon operations, including efficient multiplication and division.

* ReedSolomonDecoder Class
Implements syndrome calculation, error detection, and error correction for codewords using GF(256) math.

* PerspectiveTransformer Class
Provides methods for computing the homography matrix and warping an input image to correct for perspective distortions.

* QRCodeRecognizer Class
Manages the full recognition pipeline, including:

* Image loading and thresholding
* Finder pattern detection
* Grid extraction with perspective correction
* Codeword extraction and error correction
* Payload decoding based on QR encoding modes

However there are current limitations with the software:
* Payload decoding is fully implemented only for byte mode; other QR modes (numeric, alphanumeric, kanji) are placeholders for future expansion.
* Grid extraction assumes clear finder patterns; robustness to extreme image degradation is not yet implemented.
* Hardware acceleration has not yet been applied; the trace data and profiling hooks are preparatory steps for future optimization.

In operation the software is designed to work as follows:
First, the system loads a grayscale version of the input image and applies an adaptive thresholding operation to produce a clean binary (black and white) representation of the QR code. It then detects the three primary finder patterns by labeling connected components and calculating their centers of mass, ensuring correct localization even if the image is slightly distorted. Using these finder patterns, the system computes a full perspective transformation (homography) to rectify any skew and accurately extract a square QR grid corresponding to the specified QR version.

Once the grid is extracted, the system reads and reconstructs the raw codewords by traversing the modules in the appropriate pattern. It applies Reed-Solomon error correction to the extracted codewords to repair any corrupted data. The system then identifies the encoding mode of the payload (such as byte mode) and properly decodes the message based on QR specification standards. 

## Profiling

## Memory Usage

## Block Diagram

## Initial Suggested Hardware
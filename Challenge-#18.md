# Overview
The objective for this week's project challenge was to bridge the gap between the high-level hardware design realized in Challenge #15 and its physical representation. In essence we are focusing on translating that HDL file's logic into a more concrete, synthesizable format which is suitable for ASIC or FPGA implementation as we move into practical, low-level design.

To this end OpenLane2 was used to determine the physical synthesis with an emphasis on learning how to utilize it to transform a Register Transfer Level (RTL) description to a more transistor-level layout or FPGA configuration. 

## Design for Open Lane
The design utilized for OpenLane is the synthesizeable "qr_hw_accelerators.v" as seen from Challenge 15, which is a composite module for the warp_image and correct_errors functions. The file config.json sets the clock period to 25 nanoseconds (ns) as a standard value to evaluate the maximum frequency and throughput of the design which is described in the Results section.

## Results

## Inquiries/Problems
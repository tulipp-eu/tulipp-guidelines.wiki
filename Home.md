The purpose of this wiki it to collect guidelines generated during the TULIPP project. We expect that each partner will add on average one guideline per week.

# What is a Guideline?

A guideline is some insight that occurred while working on the project. It can be a result of:
* running experiments
* our expertise
* reading other documents
* teaching something to "a student"

# Procedure for Adding a New Guideline

To add a guideline:
1. Copy the [guideline template](Guideline-Template) into a new page
2. Fill in the sections specified in the guideline template
3. Add a link to the guideline in the list below

# Procedure for Reviewing a Guideline

To review a guideline:
1. Copy the [guideline review template](Guideline-Review-Template) into a new page
2. Fill in the sections specified in the review template
3. Add a link to the review at the bottom of the page of the guideline that you reviewed
4. Notify the person responsible for the guideline that the review is available

# Complete List of Guidelines

1. [Adjust Your Algorithm to the Underlying Architecture](Adjust-Your-Algorithm-to-the-Underlying-Architecture)
2. [Choosing a Real-time Operating System](Choosing-a-Real-time-Operating-System)
3. [Turn off the FPGA device to save power if the latencies allow it](Turn-off-the-FPGA-device-to-save-power-if-the-latencies-allow-it)
4. [Move Data Processing as Close to the Sensor as Possible](Move-Data-Processing-as-Close-to-the-Sensor-as-Possible)
5. [IP-Core-for-an-Image-Procesing-Platform,-using-FPGAs](https://github.com/tulipp-eu/tulipp-guidelines/wiki/IP-Core-for-an-Image-Procesing-Platform,-using-FPGAs)
6. [Reordering Loops can Reduce Bandwidth Requirements](Reordering-Loops-can-Reduce-Bandwidth-Requirements)
7. [Upgrading to newer parts/FPGA architectures](Upgrading-to-newer-parts-FPGA-architectures)
8. [Optimize nested loops with early exit by measuring the number of unconditional iterations](Optimize-nested-loops-with-early-exit-by-measuring-the-number-of-unconditional-iterations)
9. [Source Code Organization](Source-Code-Organization)
10. [Automating the Toolchain](Automating-the-Toolchain)
11. [Timestamp ADC samples promptly](Timestamp-ADC-samples-promptly)
12. [Save implementation time by delegating customizations to the hardware vendor](Save-implementation-time-by-delegating-customizations-to-the-hardware-vendor)
13. [Selecting PSU to supply the chosen hardware](Selecting-PSU-to-supply-the-chosen-hardware)
14. [Manage to accelerate streaming capable functions in a single accelerators](Manage-to-accelerate-streaming-capable-functions-in-a-single-accelerators)
15. [Integrating your image processing HDL code with the platform](Integrating-your-image-processing-HDL-code-with-the-platform)
16. [Use Hardware In the Loop (HIL) testing rather than wait for a final hardware](Use-Hardware-In-the-Loop-%28HIL%29-testing-rather-than-wait-for-a-final-hardware)
17. [How to get EMC2 Board communicate with an UAV](How-to-get-EMC2-Board-communicate-with-an-UAV)
18. [Use an external constant voltage reference for the ADC instead of the internal reference based on positive supply voltage (VDD)](Use-an-external-constant-voltage-reference-for-the-ADC-instead-of-the-internal-reference-based-on-positive-supply-voltage-%28VDD%29)
19. [Isolate designs to low-power domains to reduce power consumption](Isolate-designs-to-low-power-domains-to-reduce-power-consumption)
20. [Beware the parameters of external data/clocking when testing or debugging](Beware-the-parameters-of-external-data-clocking-when-testing-or-debugging)
21. [Make sure to correctly access streamed data from within accelerated function](Make-sure-to-correctly-access-streamed-data-from-within-accelerated-function)
22. [Writing for HW](Writing-for-HW)
23. [Remove recursion when aiming to parallelize code](Remove-recursion-when-aiming-to-parallelize-code)
24. [How to optimize SGM for GPGPU](How-to-optimize-SGM-for-GPGPU)
25. [Save Intermediate Storage with Dataflow Regions](Save-Intermediate-Storage-with-Dataflow-Regions)
26. [Use conditional branching carefully](Use-conditional-branching-carefully)
27. [Do not use floating point computation on FPGA](Do-not-use-floating-point-computation-on-FPGA)
28. [Avoid LibTIFF library and use raw image format](Avoid-LibTIFF-library-and-use-raw-image-format)
29. [Use EMVA1288 to compare cameras](Use-EMVA1288-to-compare-cameras)
30. [Low latency image processing over TCP IP data stream](Low-latency-image-processing-over-TCP-IP-data-stream)
31. [Major challengers to integrating hard real time image processing using neural networks in MPSoCs](Major-challengers-to-integrating-hard-real-time-image-processing-using-neural-networks-in-MPSoCs)
32. [Ensure Dataflow for FPGAs by using HLS Inline Subfunctions](Ensure-Dataflow-for-FPGAs-by-using-HLS-Inline-Subfunctions)
33. [Data logging using SD Card](Data-Logging-using-SD-Card)
34. [Avoid using heavy libraries while writing source code for embedded systems](Avoid-using-heavy-libraries-while-writing-source-code-for-embedded-systems)
35. [Start from a pure C version of the application code before to optimize it for your embedded system](Start-from-a-pure-C-version-of-the-application-code-before-to-optimize-it-for-your-embedded-system)
36. [Make sure all the developers are using the same tools versions](Make-sure-all-the-developers-are-using-the-same-tools-versions)
37. [Implement your own optimised libraries but rely on APIs from existing libraries](Implement-your-own-optimised-libraries-but-rely-on-APIs-from-existing-libraries)
38. [Arrange your data according to what works best for the hardware architecture](Arrange-your-data-according-to-what-works-best-for-the-hardware-architecture)
39. [Do not use dynamic memory allocation](Do-not-use-dynamic-memory-allocation)
40. [Optimisation method](Optimisation-method)
41. [Manage interrupts carefully](Manage-interrupts-carefully)
42. [Avoid task swapping](Avoid-task-swapping)
43. [Use TDMA to increase stability and predictability](Use-TDMA-to-increase-stability-and-predictability)
44. [Fine tune the send and receive buffers](Fine-tune-the-send-and-receive-buffers)
45. [Use Decouplers on the Input and Output AXI Stream ports for Partial Reconfiguration](Use-Decouplers-on-the-Input-and-Output-AXI-Stream-ports-for-Partial-Reconfiguration)
46. [Dynamic voltage and frequency scaling (DVFS) on ZC702](Dynamic-voltage-and-frequency-scaling-%28DVFS%29-on-ZC702)
47. [Using Dynamic Partial Reconfiguration on a Xilinx device controlled by an Operating System on the Processing System](Using-Dynamic-Partial-Reconfiguration-on-a-Xilinx-device-controlled-by-an-Operating-System-on-the-Processing-System)
48. [Dynamic Partial Reconfiguration for TULIPP ZynqMP UltraScale](Dynamic-Partial-Reconfiguration-for-TULIPP-ZynqMP-UltraScale)
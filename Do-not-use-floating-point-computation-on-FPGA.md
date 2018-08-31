## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 27 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | HW designers, System architects |
| Guideline Keywords (Category) | Code optimization, FPGA |

## Guideline advice

Using floating point computation on FPGAs without hard floating point units [1] requires multiple loop iterations for basic arithmetic operations. Hence, in order to achieve high data throughput avoid floating point operations on such architectures.

Note that even if a FPGA has hard floating point units, the number of these units is limited, which might result in the same issue.

## Insights that led to the guideline
Using floating point datatypes in the implementation of the stereo algorithm for the uav use case led to low throughput after synthesizing the code with HLS. The Xilinx Zynq, which is part of the Tulipp platform, does not provide hard floating point units. Thus the HLS cores could not be pipelined properly, as mupltiple clock cycles were needed to perform a basic arithmetic operation on the floating point values.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
If no hard floating point unit is available the developer has few options:

- If a high throughput is required, i.e. a low inition interval when pipelining the computation, the developer should try to get rid of any floating point computation.
- If floating point conputation is required, the pipeline initiation interval is to be increased in order to account for multiple clock cycles which are required for the floating point computation.


## Instantiation of the recommended implementation method in the reference platform  
Instantiation as part of FPGA implementation for the UAV use case. As high throughput is needed, the algorithm was adjusted in such a way that no flaoting point compuation is required.  

## Evaluation of the guideline in reference applications
Without the use of floating point operations an initiation interval (II) of one was achieved for the processing of each pixel. That is, a new pixel processed with each clock cycle. With floating point operation, HLS could only achieve an II of 4, resulting in a low throughput.

## References
[1] [Floating Point FPGA]( https://www.intel.com/content/dam/altera-www/global/en_US/pdfs/literature/po/bg-floating-point-fpga.pdf)

[2] [Vivado HLS User Guide](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2014_1/ug902-vivado-high-level-synthesis.pdf)

[Guidline Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2327)  

## Related guidelines
none  

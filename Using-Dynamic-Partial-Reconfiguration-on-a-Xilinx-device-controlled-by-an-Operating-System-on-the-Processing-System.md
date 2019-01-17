## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 47 |
| Guideline Responsible (Name, Affiliation) | Julian Haase, TUD |
| Guideline Reviewer (Name, Affiliation) | Philippe Millet, THL |
| Guideline Audience (Category) | Application Developers, HW Designers |
| Guideline Expertise (Category) | HW/SW Designers |
| Guideline Keywords (Category) | Dynamic Partial Reconfiguration |

## Guideline advice
General:  
- At first, you should build a working stand-alone hardware solution which is tested without the operating system.
- Additionally, it is recommended to [use decoupler](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Use-Decouplers-on-the-Input-and-Output-AXI-Stream-ports-for-Partial-Reconfiguration) in the hardware design.
- After that you write your application including the code controlling the dynamic partial reconfiguration.

Specific:
- Check, which reconfiguration interface (e.g. PCAP or ICAP in Xilinx devices) are supported by the operating system.
- Use the method which utilizes the lesser hardware (in this case PCAP).
## Insights that led to the guideline  
Usually, several bugs are expected during the development phase. If you are developing an application for an operating system which is using the programming logic of a device combining processors and FPGAs on one chip, then two big areas for possible errors arise. On one hand there is the software part and on the other hand there is the hardware part. You can minimize your application development time, if you validate the hardware with the dynamic partial reconfiguration as stand-alone before writing the code for your application.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  

Bitstream preparation:
- Build a hardware design with reconfigurable modules.
- Generate the static and the partial bitstreams.
- Test the bitstreams as stand-alone application on the hardware.

General procedure:
- Load the static and partial bitstream into the local memory of the processor.
- Configure the programming logic the first time with the static bitstream.
- Decouple the reconfigure module.
- Load the partial bitstream of the reconfigurable module via the reconfiguration interface into the programmable logic. 
- Connect the reconfigure module to the rest of the hardware.

## Instantiation of the recommended implementation method in the reference platform 
Two operating systems were used:
1. HIPPEROS: the choice of the TULIPP consortium for the reference platform
2. FreeRTOS: portable and open-source operating system suited for embedded applications

## Evaluation of the guideline in reference applications
For both operating systems a proof-of-concept has been implemented and tested.

## References
This guideline is based on the Xilinx Zynq-7000 and Ultrascale+ platform.  
[1] [Xilinx Zynq-7000 SoC - UG585](https://www.xilinx.com/support/documentation/user_guides/ug585-Zynq-7000-TRM.pdf)  
[2] [XilFPGA Library](https://github.com/Xilinx/embeddedsw/blob/master/lib/sw_services/xilfpga/doc/xilfpga.pdf)  
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2347)
## Related guidelines
[Use Decouplers on the Input and Output AXI Stream ports for Partial Reconfiguration](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Use-Decouplers-on-the-Input-and-Output-AXI-Stream-ports-for-Partial-Reconfiguration)  
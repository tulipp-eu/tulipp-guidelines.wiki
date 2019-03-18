## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 48 |
| Guideline Responsible (Name, Affiliation) | Ahmed Kamal, TUD |
| Guideline Reviewer (Name, Affiliation) | Fatima Kishwar, SUN |
| Guideline Audience (Category) | HW Designers , Application developers |
| Guideline Expertise (Category) | HW Designers |
| Guideline Keywords (Category) | Dynamic Partial Reconfiguration ZynqMP UltraScale+ |

## Guideline advice
Dynamic Partial Reconfiguration (DPR) is supported for the TULIPP ZynqMP UltraScale+ platform by using the ICAP to partially reconfigure the FPGA. PCAP is by default the primary configuration port for ZynqMP UltraScale+.  Xilfpga library is the current software driver from Xilinx to control the configuration of the ZynqMP UltraScale+ platform from the Processing System (PS) side. Unfortunately, the current version of the Xilfpga library (v4.1) does not support partial bitstream loading up to the time of writing this guideline [1]. The ICAP is recommended to be used instead of PCAP to overcome this limitation as explained in [D4.4](http://tulipp.eu/public-deliverables/d4-4-final-tool-chain/) chapter 4.

## Insights that led to the guideline  
The DPR process has to be managed from the PS side for the ZynqMP Ultrascale+ TULIPP platform.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
The ICAP is used as the configuration port to partially reconfigure the Programming Logic (PL). ICAP is accessed through the PS unit by inserting the Xilinx AXI HWICAP IP core [2] on the PL to communicate between the PS and the ICAP primitive on the PL. Therefore, the DPR process is controlled by the PS with the same behaviour as if the PCAP is used. The Xilfpga library is required to be included to the software libraries running on the ARM A53 to deselect the PCAP from the Configuration Security Unit (CSU) and select the ICAP as the configuration port by setting the (CSU_PCAP_CTRL) register to be 0x0 [3]. Also, the HWICAP driver is included to the software libraries to manage the partial bitstream loading from the DDR to the ICAP using the AXI HWICAP core through the PS.  

## Instantiation of the recommended implementation method in the reference platform 
The developer has to add the Xilinx AXIHWICAP IP core to the system block design together with the other developed modules.

## Evaluation of the guideline in reference applications
The evaluation has been done on the TULIPP Ultrascale+ board using a reconfigurable image processing application.

## References
[1] [Xilinx. Zynq Ultrascale+ MPSoC Software Developer Guide, Appendix L : XilFPGA Library (v4.1)](https://www.xilinx.com/support/documentation/user_guides/ug1137-zynq-ultrascale-mpsoc-swdev.pdf)  
[2] [Xilinx, AXI HWICAP, LogiCORE IP Product Guide, PG(134) v3.0 ](https://www.xilinx.com/support/documentation/ip_documentation/axi_hwicap/v3_0/pg134-axi-hwicap.pdf)  
[3] [Xilinx, Zynq Ultrascale+ Device, Technical Reference Manual, UG(1085) v1.8.](https://www.xilinx.com/support/documentation/user_guides/ug1085-zynq-ultrascale-trm.pdf)  
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2348)
## Related guidelines
[Use Decouplers on the Input and Output AXI Stream ports for Partial Reconfiguration](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Use-Decouplers-on-the-Input-and-Output-AXI-Stream-ports-for-Partial-Reconfiguration)  
[Using Dynamic Partial Reconfiguration on a Xilinx device controlled by an Operating System on the Processing System](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Using-Dynamic-Partial-Reconfiguration-on-a-Xilinx-device-controlled-by-an-Operating-System-on-the-Processing-System)

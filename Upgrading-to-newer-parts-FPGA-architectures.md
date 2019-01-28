## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 7 |
| Guideline Responsible (Name, Affiliation) | Timoteo García Bertoa, Sundance |
| Guideline Reviewer (Name, Affiliation) | Igor Tchouchenkov, Fraunhofer |
| Guideline Audience (Category) | HW designers |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | hardware, upgrade, fpga architecture |

## Guideline advice  
Upgrading the system, replacing the FPGA for another one  that belongs to another family, or a newer part, may reflect minor changes that can damage the hardware in case the user doesn't take the appropriate care.  

## Insights that led to the guideline 
Hardware upgrades can cause incompatibilities in software due to configuration files, which are recognizable and therefore easy to fix, but sometimes can lead into damaging the hardware. From 7 series to Ultrascale, the distribution of the logic varies, making some types of logic interface using different IO standards, requiring different range of voltage. Likewise, even from one FPGA part to another, sharing the same pinout, FPGA banks might be different, and accept different ranges of voltage. This can make the user think its applying the correct voltage when in reality is killing the device.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
The user should always take in consideration the different approaches a new family of FPGAs or a new part have when interfacing I/O. Software can detect incompatibilities when trying to write a bitstream for a different part, assuming the same pinout, recognizing different I/O standards or incompatible FPGA banks, but not always. The physical configuration in hardware through jumpers, etc, is as important as the appropriate changes in software to adapt the new hardware to the system.

A way to verify changes due to hardware updates, is creating spreadsheets, locating the different FPGA pins for the different signals available. Displaying FPGA pin, I/O Standard, Voltage range, termination (if existing), etc. is a very good approach to spot errors or possible incompatibilities between hardware parts, to determine a solution previous to software testing, avoiding damaging the hardware. The spreadsheets should be created from the original circuit schematics, unless they are already provided by the hardware supplier. 

## Instantiation of the recommended implementation method in the reference platform  
A spreadsheet for the EMC2-DP carrier board was created by Sundance, displaying the pinout for the different signals, showing in columns the modules used along the project, being Zynq Ultrascale+ the last goal. Also, FMC boards (HDMI in/out from Avnet, Camera Link from Sundance DSP) were added, to study the I/O standards used for critical interfaces where the polarity of the differential pairs might cause trouble if they appear to be swapped.

Moving from Z7015 to Z7030, the conditioning of the FPGA on Trenz modules makes both of them seem exactly the same, promising better performance and much more resources in Z7030. In reality, despite the pinout is the same, TE0715-30 has High Performance and High Range banks, while TE0715-15 only High Range. Applications where 3.3V are applied to Z7015, can be easily ported to Z7030, but always changing the I/O standards, to support up to 2.5V in the HP banks of the FPGA. Applying 3.3V on the Z7030 would damage its HP banks.

Moving from TE0715-30 to TE0820 (Ultrascale+). would mean HR+HP banks to only HP banks. 3.3V should never be applied to TE0820.
In the same way, the corresponding board files that the user imports in Vivado, can have default configurations, applying incorrect voltages if the board files have been replicated. Board files of EMC2-7015 and EMC2-7030 should be not only different at the Zynq configuration, but avoiding 3.3V in all the I/O interfaces for the Z7030.

## Evaluation of the guideline in reference applications
Progress was made throughout the project, where demos were running successfully despite the hardware upgrades.  
The project started with Zynq 7000 family and then upgraded toward the MPSoC family with zu3 and later with zu4.
Problems with polarities and voltage incompatibilities were solved using specific I/O standards, or swapping pairs by software using VHDL/Constraints in Vivado.  

## References

> <a name="EMC2-DP">[1]</a> [SoC Carrier, EMC2-DP, Sundance Multiprocessor Technology LTD, 2016.](https://www.sundance.technology/som-cariers/pc104-boards/emc2-dp/)   
> <a name="TE0715-15">[2]</a> [Zynq 7000, TE0715-15, Trenz Electronic, 2016.](https://shop.trenz-electronic.de/en/TE0715-04-15-1I-SoC-Micromodule-with-Xilinx-Zynq-XC7Z015-1CLG485I-ind.-temp.-range)    
> <a name="TE0715-30">[3]</a> [Zynq 7000, TE0715-30, Trenz Electronic, 2016.](https://shop.trenz-electronic.de/en/TE0715-04-30-1C-SoC-Micromodule-with-Xilinx-Zynq-XC7Z030-1SBG485C-com.-temp.-range)   
> <a name="TE0820-3EG">[4]</a> [Zynq Ultrascale+, TE0820-3EG, Trenz Electronic, 2017.](https://shop.trenz-electronic.de/en/TE0820-03-03EG-1EB-MPSoC-Module-with-Xilinx-Zynq-UltraScale-ZU3EG-1E-4-GByte-DDR4-SDRAM-4-x-5-cm?c=242)   
> <a name="TE0820-4EV">[5]</a> [Zynq Ultrascale+, TE0820-4EV, Trenz Electronic, 2018.](https://shop.trenz-electronic.de/en/TE0820-03-04EV-1EA-MPSoC-Module-with-Xilinx-Zynq-UltraScale-ZU4EV-1E-2-GByte-DDR4-SDRAM-4-x-5-cm?c=242)  
> <a name="FMC-CL">[6]</a> [FMC module, FMC-CL, Sundance DSP, 2017.](https://www.sundance.technology/system-on-modules-som/fmc-modules/io-modules/fmc-cl/)  
> <a name="AES-FMC-HDMI-CAM-G">[7]</a> [FMC module, AES-FMC-HDMI-CAM-G, Avnet, 2015.](https://www.avnet.com/shop/us/products/avnet-engineering-services/aes-fmc-hdmi-cam-g-3074457345635221625/ 
)  
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%237)  

## Related guidelines
none  
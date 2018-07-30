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
The user should always take in consideration the different approaches a new family of FPGAs or a new part have when interfacing I/O. Software can detect incompatibilities when trying to write a bitstream for a different part, assuming the same pinout, recognizing different I/O standards or incompatible FPGA banks, but not always. The physical configuration in hardware through jumpers, etc, is as important as the appropiate changes in sofware to adapt the new hardware to the system.

## Instantiation of the recommended implementation method in the reference platform  
Moving from Z7015 to Z7030, the conditioning of the FPGA on Trenz modules makes both of them seem exactly the same, promising better performance and much more resources in Z7030. In reality, despite the pinout is the same, TE0715-30 has High Performance and High Range banks, while TE0715-15 only High Range. Applications where 3.3V are applied to Z7015, can be easily ported to Z7030, but always changing the I/O standards, to support up to 2.5V in the HP banks of the FPGA. Applying 3.3V on the Z7030 would damage its HP banks.
Moving from TE0715-30 to TE0820 (Ultrascale+). would mean HR+HP banks to only HP banks. 3.3V should never be applied to TE0820.
In the same way, the corresponding board files that the user imports in Vivado, can have default configurations, applying incorrect voltages if the board files have been replicated. Board files of EMC2-7015 and EMC2-7030 should be not only different at the Zynq configuration, but avoiding 3.3V in all the I/O interfaces for the Z7030.

## Evaluation of the guideline in reference applications
TBD

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%237)  

## Related guidelines
none  
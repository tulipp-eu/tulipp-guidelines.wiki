## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 13 |
| Guideline Responsible (Name, Affiliation) | Timoteo García Bertoa, Sundance |
| Guideline Reviewer (Name, Affiliation) | Igor Tchouchenkov, Fraunhofer |
| Guideline Audience (Category) | HW designers, System architect |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | Power, PSU, hardware |

## Guideline advice  
The user should choose the appropiate PSU when testing the corresponding application on the hardware. For low-powered boards, PC PSUs are not always providing the correct voltages.

## Insights that led to the guideline  
Some of the partners within the Tulipp project have faced the issue of finding "harware not working", when trying their use-case on the Tulipp board. The solution provided in many cases was replacing the PSU for another one that provides the correct voltages, or add a complementary load to pull from the PSU enough current. (i.e. connecting a hard disk to one of the SATA connectors of the PSU)

## Recommended implementation method of the guideline along with a solid motivation for the recommendation 
The user should always have in mind that the Tulipp board expects 12V,5V and 3.3V as input. From the PSU to the power connector onboard, sometimes there is as a voltage loss. As well, the PSU may be providing not enough voltage to the board, requiring more load, or having to be replaced by another PSU. To find this out, the user should measure the voltage onboard, using a multimeter or any other instrument capable of this task.

## Instantiation of the recommended implementation method in the reference platform 
The EMC2 has JP8,JP7 as reference for the voltages. Depending on the position, the user can measure 3.3V, 1.8V and 2.5V. 5V can be measured at the power connector. In case of using a PCIe/FMC application, 12V can be measured at the power connector too.
If the voltage measured on the 3.3V pin results less than 3.2V, the user should suspect a possible miss functionality of the board, and try to achieve a proper level. 

## Evaluation of the guideline in reference applications

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2313)  

## Related guidelines
none  

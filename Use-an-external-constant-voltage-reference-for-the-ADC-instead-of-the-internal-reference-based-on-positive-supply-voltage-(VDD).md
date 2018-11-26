## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 18 |
| Guideline Responsible (Name, Affiliation) | Asbjørn Djupdal, NTNU |
| Guideline Reviewer (Name, Affiliation) | Graeme Parker, Sundance |
| Guideline Audience (Category) | HW designers |
| Guideline Expertise (Category) | HW designers |
| Guideline Keywords (Category) | ADC, measurement |

## Guideline advice  
Use an external constant voltage reference device for the ADC instead of the internal reference based on positive supply voltage (VDD)
 
## Insights that led to the guideline  

Positive supply voltage drifts with temperature and varies with load.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation 

Use constant voltage reference chips such as LM385 or LT1009. Check the accuracy of both the FPGA being used and the external reference chip. Xilinx Zynq-7000 and Artix-7 both have a internal references with stated accuracy of 1%. MicroSemi Fusion internal reference is better at 0.9%. Better still is the LT1009 at 0.2%. Some versions of the common LM385 are only 2.4%.
 
## Instantiation of the recommended implementation method in the reference platform  

Lynsyn, the power measurement board, part of the power measurement utility (STHEM), uses LT1009 as a constant 2.5V reference.

## Evaluation of the guideline in reference applications

The lynsyn board could have been used with the internal reference voltage derived from VDD.  This would have made the ADC accuracy dependent on the accuracy of the power supply, and susceptible to noise from all devices drawing current from VDD.  By using the LT1009, the accuracy is 0.2%. 

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2318)  

## Related guidelines
none  

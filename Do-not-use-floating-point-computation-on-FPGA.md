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

Using floating point computation in FPGAs requires multiple loop iterations for basic arithmetic operations. Hence, in order to achieve high data throughput try to avoid floating point operations.

## Insights that led to the guideline  
Using floating point penalties in the Semi-Global-Matching (SGM) algorithm led to low throughput, as HLS cores could not be pipelined, due to conversion from floating point to signed/unsigned.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
Avoid floating point operations if possible.

## Instantiation of the recommended implementation method in the reference platform  
Instantiation as part of FPGA implementation of the UAV-Use-Case.

## Evaluation of the guideline in reference applications
TBD

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2327)  

## Related guidelines
none  

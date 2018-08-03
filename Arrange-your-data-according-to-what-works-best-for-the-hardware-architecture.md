## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 38 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | TBD, TBD |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Application developers |
| Guideline Keywords (Category) | optimisation |

## Guideline advice



## Insights that led to the guideline

When we implemented the Medical use case on several targets, we had to arrange the data in a way that is more efficient for each target.

Developers that are used to general purpose processor don't care about the organisation of the data. They usually develop the application for best maintainability and reusability.
But when an application code has to be ported on a processing unit with accelerators, then data organisation will impact drastically the performance.

GPGPUs are parallel processors which have been designed to efficiently use DDR bandwidth. There is a specific hardware part in the chip that deals with memory access and tries to organise the data to maximize the burst utilisation and to minimize the memory page changing.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation



## Instantiation of the recommended implementation method in the reference platform



## Evaluation of the guideline in reference applications




## References
[Optimizing embedded software for power efficiency: Part 3 – Optimizing data flow and memory](https://www.embedded.com/design/power-optimization/4430266/Optimizing-embedded-software-for-power-efficiency--Part-3---Optimizing-data-flow-and-memory-)     
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2338)  

## Related guidelines


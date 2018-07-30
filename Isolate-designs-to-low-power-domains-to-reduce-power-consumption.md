## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 20 |
| Guideline Responsible (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Reviewer (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Audience (Category) | System architect |
| Guideline Expertise (Category) |  |
| Guideline Keywords (Category) | Power optimization, Power measurement |

## Guideline advice
Isolate functionality to power domains to reduce power consumption
 
## Insights that led to the guideline 
Zynq UltraScale+ MPSoC has three power domains -- full-power, low-power, and PL domains. Each domain has components that can be clock-gated. Not using entire power domains saves more power than using all domains with optimized clock-gating.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation
Constrain applications to work with low-power domains.
  
## Instantiation of the recommended implementation method in the reference platform  
TULIPP project applications X, Y and Z avoid the full-power domain entirely, and use low-power and PL domains.

## Evaluation of the guideline in reference applications
TODO.

## References
<a name="wp482-zu-pwr-perf-pdf">[1]</a> [Managing Power and Performance with the Zynq UltraScale+ MPSoC (.PDF)](https://www.xilinx.com/support/documentation/white_papers/wp482-zu-pwr-perf.pdf)  
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2319)  

## Related guidelines
none
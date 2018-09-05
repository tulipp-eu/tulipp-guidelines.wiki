## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 20 |
| Guideline Responsible (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Reviewer (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Audience (Category) | HW designers, System architects |
| Guideline Expertise (Category) | HW designers |
| Guideline Keywords (Category) | Energy efficiency |

## Guideline advice
Isolate functionality to power domains to reduce power consumption.
 
## Insights that led to the guideline
High-performance embedded platforms commonly include different power domains that can be independently clock-gated or power-gated. With clock-gating, the selected domain is not clocked and therefore transistors do not switch -- saving dynamic power. With power-gating the power supply of the domain is cut -- saving both dynamic and static power. A disadvantage of power-gating is that state elements (e.g., registers, memory) loose their contents. Thus, application state must be restored when the domain is powered up.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation
Constrain applications to work with low-power domains. Carefully trade the benefits of entering a power saving mode against the overheads of resuming application execution.
  
## Instantiation of the recommended implementation method in the reference platform
**TODO: We need to give some more information about the power domains of the UltraScale+ here.**

Zynq UltraScale+ MPSoC has three power domains -- full-power, low-power, and PL domains. Each domain has components that can be clock-gated. Not using entire power domains saves more power than using all domains with optimized clock-gating.

## Evaluation of the guideline in reference applications
**TODO: We need to give some measurements of the power modes from the reference platform, possibly with the low power modes applied to one of the benchmarks we have running.**

## References
<a name="wp482-zu-pwr-perf-pdf">[1]</a> [Managing Power and Performance with the Zynq UltraScale+ MPSoC (.PDF)](https://www.xilinx.com/support/documentation/white_papers/wp482-zu-pwr-perf.pdf)  
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2319)  

## Related guidelines
none
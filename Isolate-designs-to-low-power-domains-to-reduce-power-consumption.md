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

#### Case Studies

* Reset
    Normal Reset
* Reset Catch
    Waiting to be started (A53)
* Suspend
    Waiting to be started (R5)
* Finished  
    Normal program has finished execution, e.g. returned from main
* Compute  
    Artificial compute workload crunching numbers
* Memory  
    Artificial memory workload compying stuff
* WFI  
    Core is waiting for interrupt
* PL  
    Reprogramming PL


| Case | A53-0 | A53-1 | A53-2 | A53-3 | R5-0 | R5-1 |
|-|-|-|-|-|-|-|
| 1 | Reset | Reset | Reset | Reset | Reset | Reset |
| 2 | Reset Catch | Reset Catch | Reset Catch | Reset Catch | Reset | Reset |
| 3 | Reset Catch | Reset Catch | Reset Catch | Reset Catch | Suspend | Suspend |
| 4 | Finished | Finished | Finished | Finished | Finished | Finished |
| 5 | Compute | Compute | Compute | Compute | Compute | Compute |
| 6 | Memory | Memory | Memory | Memory | Memory | Memory |
| 7 | WFI | WFI | WFI | WFI | WFI | WFI |
| 8 | Finished | Reset Catch | Reset Catch | Reset Catch | Reset | Reset |
| 9 | Compute | Reset Catch | Reset Catch | Reset Catch | Reset | Reset |
| 10 | Memory | Reset Catch | Reset Catch | Reset Catch | Reset | Reset |
| 11 | WFI | Reset Catch | Reset Catch | Reset Catch | Reset | Reset |
| 12 | PL | Reset Catch | Reset Catch | Reset Catch | Reset | Reset |

#### Power Measurements

Runtime: 10s

| Case | Power [W] | Energy [J] |
|-|-|-|
| 1  | 3.01465 | 30.1462 |
| 2  | 3.01304 | 30.1300 |
| 3  | 3.04841 | 30.4838 |
| 4  | 5.49827 | 54.9820 |
| 5  | 5.66150 | 56.6142 |
| 6  | 6.66712 | 66.6710 |
| 7  | 4.95719 | 49.5715 |
| 8  | 5.12453 | 51.2451 |
| 9  | 5.16048 | 51.6047 |
| 10 | 5.47186 | 54.7184 |
| 11 | 5.02270 | 50.2265 |
| 12 | 5.20629 | 52.0624 |

## References
<a name="wp482-zu-pwr-perf-pdf">[1]</a> [Managing Power and Performance with the Zynq UltraScale+ MPSoC (.PDF)](https://www.xilinx.com/support/documentation/white_papers/wp482-zu-pwr-perf.pdf)  
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2319)  

## Related guidelines
none
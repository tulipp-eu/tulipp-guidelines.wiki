## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 20 |
| Guideline Responsible (Name, Affiliation) | Timoteo García Bertoa, Sundance |
| Guideline Reviewer (Name, Affiliation) | Magnus Peterson, Synective Labs |
| Guideline Audience (Category) | HW designers |
| Guideline Expertise (Category) | HW designers |
| Guideline Keywords (Category) | Debugging, testing |

## Guideline advice  
Beware the parameters of external data/clocking when testing or debugging, as it can lead to misunderstanding when the problem resides on the external patterns provided to the system in order to debug.

## Insights that led to the guideline  
The EMC2 provides an external SMA input connector (J5), to apply external clocking/data. One of the ways of scoping internal signals in Vivado is instantiating an ILA core (Integrated Logic Analyzer), which needs a clock input that belongs to the clock domain of the signals the user wants to scope.  
Certain designs run under clock domains that are not appropriate for the user to use the ILA core, as the frequency of the sampling clock for the core might be too high, and therefore, to scope a certain range of the signals, the depth of the ILA must be very high, which is a limitation on the size of the FPGA in terms of resources. 

An easy way to scope internal signals of a design that run under a very fast clock, assuming the user just needs to see the behavior of these, is using an external clock, asynchronous to the signals, but easily modifiable, being the user able to inject the desired frequency to increase/reduce samples shown in the ILA for the same amount of resources in the FPGA.  

Using this strategy in order to test has its risks, and the user must be aware of the trade-off before thinking that the design is not working appropriately, when in reality the external clocking is not being applied correctly.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
When injecting an external clock through J5 in the EMC2, the user must remember that this connector is connected straight away to an IO pin of the FPGA, and therefore, if the external clock is generated from a signal generator with internal 50Ohms, the amplitude of the clock might not be enough for the FPGA to detect it as a clock input. 
This will make the ILA core never run, and therefore the user may blame the design without noticing the ILA core is not fed properly with a free-running clock.
Always measure the voltage levels, frequency and amplitude of the external clocks applied to an FPGA in order to test, to discard the possibility of reduced amplitude in an IO pin, avoiding the user being led to a wrong diagnose.

## Instantiation of the recommended implementation method in the reference platform  
When using J5 to use external clocks on the EMC2, make sure the amplitude is 1.8, 2.5 or 3.3V peak to peak (depending on the IO standard applied through the jumpers) at the output of your signal generator, regarding the possible internal resistors within the device, so that the FPGA receives the correct levels into the corresponding IO pin.

This guideline applies to FPGA debugging with a logic analyzer. It shows how the hardware interfaces must be made available to be able to correctly diagnose hardware problems. This is a recommendation for building hardware platform to always let some signals available for debug AND to be aware of the proper way to interpret the output when the hardware runs faster than the analyzer.

## Evaluation of the guideline in reference applications
This solution was useful to debug a camera link demo, where the video data was being analysed in order to check the interface protocol, assuming the possible misalignment or delays an asynchronous clock might bring into the design. The user thought that it wasn't working, when the external clock was wrongly applied, leading to fake information or malfunctioning.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2320)  

## Related guidelines
none  

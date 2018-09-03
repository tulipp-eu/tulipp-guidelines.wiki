## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 3 |
| Guideline Responsible (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Reviewer (Name, Affiliation) | Timoteo García Bertoa, Sundance |
| Guideline Audience (Category) | System architect |
| Guideline Expertise (Category) | HW designers |
| Guideline Keywords (Category) | Energy efficiency, FPGA |

## Guideline advice

Turning SRAM-based FPGA devices off to save active power may turn out to be counter-productive. FPGA devices can draw a high amount of power during start-up. This can deplete energy in batteries quickly if the device is powered on and off repeatedly.

## Insights that led to the guideline

It is traditional wisdom to turn off unused GPUs and CPUs to save power. However, this wisdom does not transfer to SRAM-based FPGA designs since they have to be reconfigured when powered on. Reconfiguration consumes extra power. The trade-offs are different for FPGAs that use non-volatile memory to store configuration data.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

Measure the currents and power drawn when the FPGA device is powered on, being configured, in standby, and active. Include these measurements in system design and dynamic power management decisions.

Power-on current can be very high if the power-on sequencing is incorrect or the temperature is outside the recommended range. Configuration current can be higher than active power for low-power designs. SRAM-based FPGA devices draw current to restore configuration from non-volatile memory. Standby current is drawn all the time the device is powered on and active current when the device is active i.e., performing computation.

## Instantiation of the recommended implementation method in the reference platform

Not all vendors provide power measurement capability on-board. This is true for the for the EMC2DP, a predecessor for the reference platform. NTNU has constructed a general-purpose, fine-grained, high-frequency power monitoring device for the EMC2DP.  This device will enable programmers to easily measure currents and power drawn when the FPGA device is powered on, being configured, in standby, and active. We expect to adopt the device to the reference platform (when available) in case it does not contain an equivalent power monitoring capability on-board.

## Evaluation of the guideline in reference applications

__TODO: How much power does the FPGA draw while being programmed compared to when it is idle__

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%233)  

## Related guidelines
None  
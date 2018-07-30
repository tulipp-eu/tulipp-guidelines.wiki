## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 11 |
| Guideline Responsible (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Reviewer (Name, Affiliation) | Magnus Peterson, Synective Labs |
| Guideline Audience (Category) | System architect |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) |  Sampling, performance analysis |

## Guideline advice

When sampling an analog signal using an ADC, timestamp the samples as close as possible to the sampling instant.

## Insights that led to the guideline  

A free-running ADC enables sampling an analog signal at a high frequency. Samples from the ADC are typically sent over a serial link to a host computer for timestamping and further processing. These timestamps do not capture the timing nature of the analog signal accurately due to cable latency, buffering by the serial communication stack, and unpredictable OS scheduling of the processing program.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  

Timestamp ADC samples promptly i.e., as close as possible to the ADC sampling instant and before sending the over the serial link to the processing program on the host computer. This ensures that the timestamps reflect the timing nature of the analog signal. 

## Instantiation of the recommended implementation method in the reference platform  

The current sensor board called Lynsyn built to measure power consumption of the EMC2DP timestamps ADC samples before sending over serial link to the host computer.

## Evaluation of the guideline in reference applications

TODO: Compare timestamping accuracy for TULIPP reference application X for two cases: timestamping at host-side and timestamping at current sensor-side.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2311)  

## Related guidelines
none  


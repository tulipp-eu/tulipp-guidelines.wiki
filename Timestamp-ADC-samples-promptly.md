# Guideline advice

When sampling an analog signal using an ADC, timestamp the samples as close as possible to the sampling instant.

# Category of the guideline  

Sampling, performance analysis

# Insights that led to the guideline  

A free-running ADC enables sampling an analog signal at a high frequency. Samples from the ADC are typically sent over a serial link to a host computer for timestamping and further processing. These timestamps do not capture the nature of the analog signal accurately due to cable latency, buffering protocol of the serial communication stack, and unpredictable OS scheduling.

# Recommended implementation method of the guideline along with a solid motivation for the recommendation  

Timestamp the sample as close as possible to the ADC sampling instant and before sending the samples over the serial link to the processing program on the host computer.

# Instantiation of the recommended implementation method in the reference platform  

The current sensor board called Lynsyn built to measure power consumption of the EMC2DP timestamps ADC samples before sending over serial link to the host computer.

# Evaluation of the guideline in reference applications

TODO: Compare timestamping accuracy for TULIPP reference application X under two cases: timestamping at host-side, timestamping at current sensor-side.
## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 38 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | Muhammad Ali, TUD |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Application developers |
| Guideline Keywords (Category) | optimisation |

## Guideline advice

While optimizing the application for a given target, the data structure and organisation in memory must also be optimised for the hardware accelerators to deliver their full potential.

## Insights that led to the guideline

When we implemented the Medical use case on several targets, we had to arrange the data in a way that is more efficient for each target.

Developers that are used to general purpose processor don't care about the organisation of the data. They usually develop the application for best maintainability and reusability.
But when an application code has to be ported on a processing unit with accelerators, then data organisation will impact drastically the performance.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

GPGPUs are parallel processors which have been designed to efficiently use DDR bandwidth. There is a specific hardware part in the chip that deals with memory access and tries to organise the data to maximize the burst utilisation and to minimize the memory page swapping. GPGPUs also have internal memory hierarchy which is partly available to programmers. 
Combining the behaviour and the memory sizes make the GPGPU a complex processor for which it is impossible to predict the best way to organise the data arrays and to map it to the processors through the OpenCL or CUDA paradigms.
So the best way is to try several configuration and to use the one that gives to the best performance.

FPGA are also parallel architectures but optimized for data streams. They are very good at processing flows of data with pipelined set of functions. According to this, it will not be efficient to let the FPGA access DDR memory randomly. The best way will be to implement the application the way it uses streams of data. FPGAs are particularly an a target of choice when you get data directly streamed out from the sensor. This can allow very low latency computation and avoid to implement huge amount of memory which can save power consumption.

Myriad 2 processor is a processor designed for IoT and image processing. This is an SoC with 12 accelerators for image processing. These accelerators, called SHAVE, have access to a high-speed, local and dedicated memory called CMX. In order to get the best performance from the SHAVE it is necessary to load the data in the CMX memory. However, the CMX memory has 16 banks (1 bank per SHAVE) and is only 2MB which makes 128 KB per bank. The SoC is connected to a 128MB DDR (another version of the chip comes with 256 MB DDR) which allows to store at least a complete 1024x1024x4 Bytes image. The difficulty is then to schedule the data movements between the DDR and the CMX so that the processing never stops and to maximize the chip utilization. In order to do this, the data has to be organized in patches and the application is modified to work on windows sliding over the image.

## Instantiation of the recommended implementation method in the reference platform

The libraries that come with the reference platform have been optimised to take memory organisation into account.
Through the tool chain, the performance of a chosen data organisation can be evaluated for performance both in time spent for the processing and in required power consumption. 

## Evaluation of the guideline in reference applications

During the evaluation of several chips for the medical use case, the application was optimised for each target and the data was arranged to use the chips at its best performance potential.
This allowed us to fairly compare the targets.

## References
[Myriad 2](https://www.hotchips.org/wp-content/uploads/hc_archives/hc26/HC26-12-day2-epub/HC26.12-6-HP-ASICs-epub/HC26.12.620-Myriad2-Eye-Moloney-Movidius-provided.pdf)    
[Optimizing embedded software for power efficiency: Part 3 – Optimizing data flow and memory](https://www.embedded.com/design/power-optimization/4430266/Optimizing-embedded-software-for-power-efficiency--Part-3---Optimizing-data-flow-and-memory-)     
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2338)  

## Related guidelines
none

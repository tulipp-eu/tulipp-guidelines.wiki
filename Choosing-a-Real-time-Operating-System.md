## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 2 |
| Guideline Responsible (Name, Affiliation) | Antonio Paolillo, HIPPEROS |
| Guideline Reviewer (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Audience (Category) | OS designers, System architect |
| Guideline Expertise (Category) | OS designers |
| Guideline Keywords (Category) | Component selection |

## Guideline advice  
The RTOS should be chosen based on the application requirement. You need to choose the RTOS to be used based on the requirements regarding performance, safety/reliability, timing, resources utilization and required devices and services. If your design requires high performance, meaning that you need to use a multicore CPU and/or hardware accelerators (e.g. FPGAs), it is recommended to use an RTOS that supports those devices.

If your design needs a high degree of reliability, you have to choose an RTOS that can provide that level of reliability with features such as time & space isolation, watchdogs or self-repair. If you need to satisfy some industrial safety norm, you need to make sure that the RTOS is certifiable at the required level. Otherwise, a more common, non-safety certifiable RTOS will be enough.

If your design requires hard real-time behaviour, then you need to choose an RTOS that can warranty on time execution by design and never rely on having a performance that is “good enough on average”. Average timings are anecdotic for a real-time system: it is the worst case execution time that must be met. It is also recommended to estimate the effect of latencies and jitter on system performance.

The choice of RTOS must be made according to the hardware constraints of the target platform regarding memory, power and other limited resources. In particular, the footprint of the RTOS and middleware can have a significant impact if memory is limited, or even when not limited the fact that the RTOS kernel is small means it could be cache resident so that OS overheads is minimal. This can be a major different when compared to large general purpose Oss. Regarding power, support for low power features (e.g. DVFS) at the RTOS level is recommended for low power designs.

The chosen RTOS must be able to run on the target platform and drivers for the required devices and services should be either available or foreseen as part of the development. It is recommended to limit device and service support to the strict necessary and not to clutter the system with support for unnecessary devices. This is the reason to recommend an RTOS based on modular micro kernel architecture.

## Insights that led to the guideline
This recommendation is based on theoretical and experimental background information regarding real-time systems for critical applications.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation
This guideline has to be followed before implementation. It is recommended to make a short list of possible RTOS choices and compare different products based on the criteria given in the recommendation and on their impact on the final design.

## Instantiation of the recommended implementation method in the reference platform
The choice of RTOS for the reference platform (HIPPEROS) was made based on this recommendation taking into account the requirements for the Tulipp use cases.

## Evaluation of the guideline in reference applications
The operating system is tested on the medical use case and necessary to copy with the requirement to never lose any frame. The RTOS ensure that the tasks are always executed the way it is defined at design time.


## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%232)  

## Related guidelines
none  
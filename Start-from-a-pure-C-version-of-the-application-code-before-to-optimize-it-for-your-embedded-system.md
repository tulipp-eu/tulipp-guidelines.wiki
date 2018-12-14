## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 35 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | Boitumelo Ruf, FHG |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Application developers |
| Guideline Keywords (Category) | optimisation |

## Guideline advice

When porting an application to an embedded system, start by writing a pure C version of your application prior to do any optimisation of the code.

## Insights that led to the guideline
When we worked on the medical use case, we got a C++ source code implemented on Linux and linked against several libraries.
The first target we wanted to evaluate was the NVidia Tegra X2 SoC (TX2). Since the TX2 runs an Ubuntu Linux, we just recompiled the code with the libraries and let it run on the ARM processor.
It was running but the performances were very poor and we wanted to make use of the GPU matrix.
Because the code was based on image format and C++ classes that manipulated the images, it was tricky to identify the part of the code that we could change, but even when it was possible, we did not get the performances we were expected.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

Because optimisation will add target dependency on the source code, it is necessary that the code you start from has low to no dependency on code that you cannot modify.
We advice that you get ride of the libraries that you cannot modify or that are too complex, and we advice also to use C code rather than C++ as it will also make it simpler for optimisation and maintainability of the source code.

When the application has to be ported on an operating system (OS) it might also not allow you to use C++ and, because each operating system has its own APIs, you will have to rewrite the parts of the code that have to rely on the OS libraries. These libraries might not be compatible with the libraries used on the PC that was used at first to develop the application.

## Instantiation of the recommended implementation method in the reference platform

The reference platform implemented in Tulipp (hardware platform + operating system + libraries + tool chain) does not use C++ and relies on C code and the APIs of the HIPPEROS operating system.
Since the code could be adapted to several platforms, we isolated the target dependent code in a set of files that has to be adapted when porting the software onto another hardware platform.
We expect the application to have the same implementation strategy.

## Evaluation of the guideline in reference applications

We rewrote the medical use case from C++ to C code, removing at the same time the library dependencies.
From this pure C code we wrote an optimised version for Tegra X2 which allowed us to get the expected performances.
Then the very same unoptimised C code was optimised again to a Myriad2 dependent version and to a Zynq dependant version.
We therefore have five versions of the same application:
1. the C++ reference application developed on a Linux PC and based on Linux libraries
2. the pure C reference developed on a Linux PC which allowed us to compare the results with the C++ reference application
3. the Tegra X2 optimised version
4. the Myriad 2 optimised version
5. the Zynq optimised version. This version is using the whole Tulipp platform with the HIPPEROS and SDSoC is used to accelerate the processing on the FPGA matrix.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2335)  

## Related guidelines
28. [[Avoid LibTIFF library and use raw image format]]
34. [[Avoid using heavy libraries while writing source code for embedded systems]]

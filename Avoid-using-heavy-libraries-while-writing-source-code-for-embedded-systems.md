## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 34 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | Najdet Charaf, TUD |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Application developers |
| Guideline Keywords (Category) | Libraries, hardware optimisation, cross-compilation |

## Guideline advice

Avoid linking against heavy libraries (e.g. LibTIFF, openCV...) while porting the application onto embedded systems.
Even though such libraries will save time during the design of the algorithm, taking care of the image manipulation and storage, it will also strongly influence the design of your code and use a lot of memory resources.

## Insights that led to the guideline
While we were porting the medical use case on the Tegra family processors, we got difficulties to integrate LibTIFF library. One difficulty leads on the memory resources used by the library while doing image compression and decompression, another difficulty was the time spent by the library in such image manipulation. Such behavior does not match well with embedded systems.
Another problem comes also while linking the application code against these libraries because they are usually not available on RTOS or bare metal. 
Then you have two options:
1. do not use the library and rewrite the source code without it
2. compile the library on the target

Option 2 is actually not an option as you will notice that the library has a lot of dependencies down to the operating system which makes it almost impossible to port to the embedded system.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

Write the source code based on light data formats (i.e. no compression) that can be manipulated with simple code.
During development phase, also convert manually (or with scripts) all test images from complex format (e.g. TIFF) into either PPM/PGM images or hexdump format to avoid dependency issues during cross-compilation for RTOS implementations.  

When testing the algorithm on a live image sensor, discard heavily openCV-dependent libraries and work on the raw data flow from the image sensor. Use C programming language so as to work according to Kahn Process Network programming rules.

## Instantiation of the recommended implementation method in the reference platform

The reference platform is opened, all the specifications are available, and do not require any specific data format.
The application developer has to take care of the data format and data conversion.
Since we deal with embedded systems, we did not include any libraries from the Linux world.
Because the platform includes an FPGA, it is also highly recommended to stream the data in the FPGA rather than letting the FPGA access the data from an external memory bank.

## Evaluation of the guideline in reference applications

For the medical use case we removed all the dependencies to external libraries, changed the application to use only raw data formats and rewrote all the filters which were relying on these libraries.
This allowed us to compile the source code onto the three targets we wanted to evaluate (Tegra X2, Myriad 2, Zynq).
From this source code, we could then rework the source code to optimise it on each target.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2334)  

## Related guidelines
28. [[Avoid LibTIFF library and use raw image format]]


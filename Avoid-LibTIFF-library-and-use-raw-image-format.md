## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 28 |
| Guideline Responsible (Name, Affiliation) | Alvin Sashala Naik, Thales |
| Guideline Reviewer (Name, Affiliation) | Michael Grinberg, Fraunhofer |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | Image decompression libraries, hardware optimisation, cross-compilation |

## Guideline advice

Avoid heavy libraries (e.g. LibTIFF) and use raw image format instead.
Even though such libraries will save time during the design of the algorithm, taking care of the image manipulation and storage, it will also strongly influence the design of your code and use a lot of memory resources.

## Insights that led to the guideline
While we were porting the medical use case on the Tegra family processors, we got difficulties to integrate LibTIFF library. One difficulty leads on the memory resources used by the library while doing image compression and decompression, another difficulty was the time spent by the library in such image manipulation. Such behaviour does not match well with embedded systems.
 implemented either on RTOS or bare metal.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

During development phase, convert manually all test images from complex format (e.g. TIFF) into either PPM/PGM images or hexdump format to avoid dependency issues during cross-compilation for RTOS implementations.  

## Instantiation of the recommended implementation method in the reference platform

When testing the algorithm on a live image sensor, discard heavily openCV-dependent libraries and work on the raw data flow from the image sensor. Use C programming language so as to work according to Kahn Process Network programming rules.

## Evaluation of the guideline in reference applications
TBD

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2328)  

## Related guidelines
34. [Avoid using heavy libraries while writing source code for embedded systems](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Avoid-using-heavy-libraries-while-writing-source-code-for-embedded-systems)

## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 37 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | Asbjørn Djupdal, NTNU |
| Guideline Audience (Category) | OS designers |
| Guideline Expertise (Category) | OS designers, Application developers |
| Guideline Keywords (Category) | optimisation |

## Guideline advice

Implement your own optimised version of a subset of the libraries you need for your application while respecting the APIs of the original library.

## Insights that led to the guideline

The use of libraries to develop application code allows to develop faster and safer as you don't have to rewrite always the same functions again and again for each new application.
However, to benefit from the hardware accelerators and get the best performances out of the computing platform, it is required to optimise the code of the library to use the available hardware accelerators and to schedule the functions in order to maximize the utilisation of the hardware resources. 

Even though some libraries, like OpenCV, are available on several targets (e.g. Intel processors or NVIDIA Graphical processors) they have not been optimised for all the set of architectures you might find.
When the optimised code is available, it is often not optimised for all the family of processors. For instance, an given optimisation on the data size and array organisation for an NVIDIA Tesla GPGPU will most likely not be as efficient on a Tegra X2 GPGPU and will require another set of parameters for the data size and organisation.

For a given application domain, you may also have a set of filters that are combined in an efficient way. To this end, one will probably create a dedicated filter function for that particular filters chain which can be optimised all together to avoid calling several functions and thus improve the locality of the calculation and the performance of the application.

For all these reasons, it will be better to build a in-house library. But pay attention not to reinvent the wheel each time you create a new library.

Common libraries are often open source and the API is largely available and documented. It is always worth to understand how the API and the structure of the library was build and the underlying reasons that pushed people to produce that API. Some of the tricks that one may wonder why they have bin made the way it is become obvious when one tries to actually propose such an API and implement the library.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

Because a consistent, useful and documented API is not obvious to produce, it is better to understand the existing ones, to select a subset that is actually needed for the application domain and to implement the optimised version of this subset in the product. 
It will save a lot of time, bugs and will allow optimisation. At the same time, it will limit the size of the library to the minimal size actually needed by the application.

## Instantiation of the recommended implementation method in the reference platform

During the Tulipp development of the operating system we also discussed the best way to implement libraries on top of the operating system so that the libraries can be optimised for both the hardware and the operating system.
Since the application developers already had in mind a set of library they are used to, we selected a subset of these libraries - i.e. the main functions mostly used - and we chose to implement them while keeping the API.

## Evaluation of the guideline in reference applications

A subpart of OpenCV has been developed on top of Hipperos. A demo application has been developed by Hipperos.
Even though the use case application do not use OpenCV, it is actively used by the ecosystem developed around the project. After the tutorial we gave them during the Hipeac conference, they will start developing their application on top of our software stack.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2337)  

## Related guidelines

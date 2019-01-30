## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 44 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | Boitumelo Ruf, FHG |
| Guideline Audience (Category) | Application developers, System architects |
| Guideline Expertise (Category) | Application developers, System architects |
| Guideline Keywords (Category) | optimising the communication |

## Guideline advice

The send and receive buffers of the communication mediums must be sized for each application big enough to avoid the concertina effect but as small as possible to use as little memory resources as possible.

## Insights that led to the guideline

Concertina effects can occur when a data flow or a pipeline has to stop at some stage.
Like in traffic jam, it will then propagate in the pipeline and reduce the performance of the whole system.

This effect arise mostly when a task in the pipeline has variability (either it needs a variable time to compute or it delivers a variable amount of data). This variability has to propagate in the system and will impact the neighbor tasks.
To limit the impact of variability, input and output buffers are used to isolate one task from the behavior of the neighbors. The upstream neighbors will write their output buffers. A communication medium (most likely with a DMA) will transfer the data from that output buffer to the downstream neighbors' input buffers.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

The basic implementation is to have a total of 4 buffers. 2 input buffers and 2 output buffers.
One input buffer is used for the task to read data from, the other input buffer is used by the communication medium to write data in.
One output buffer is used by the task to write the processed data, the other output buffer is used by the communication medium to read data from.

Since the required number of buffers strongly depends on the scheduling of the application, it must be given the application developer a mean to configure the number and the size of these buffers.

## Instantiation of the recommended implementation method in the reference platform

The operating system allows the user to configure the communication medium.
To be checked with Antonio...

## Evaluation of the guideline in reference applications

To be checked with Antonio...

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2344)  

## Related guidelines

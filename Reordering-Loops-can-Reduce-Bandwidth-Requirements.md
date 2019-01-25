## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 6 |
| Guideline Responsible (Name, Affiliation) | Magnus Peterson, Synective Labs |
| Guideline Reviewer (Name, Affiliation) | Ariel Podlubne, TUD |
| Guideline Audience (Category) | Toolchain designers, Application developers |
| Guideline Expertise (Category) | Application developer, FPGA programmer |
| Guideline Keywords (Category) | Code optimization |

## Guideline advice

Many image processing algorithms consist of several layers of nested loops. 

By rearranging the order of the loops, you can in many cases reduce the required memory bandwidth and thus increase the processing speed. Try to find the loop-order that let the inner loop(s) work with local data.

For CPU implementations, this means to maximize the utilization of the memory cache. For FPGA based systems it means to find a structure where most data accesses use the FPGA internal memory (BRAM etc, as opposed to external DDR)

## Insights that led to the guideline  

There is a large difference in memory bandwidth and latency for cache memory/internal FPGA memory compared to external accesses. So the more the cache/internal FPGA memory can be used, the better.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

Carefully evaluate the memory access patterns of your algorithm.

If an FPGA is your target, try to understand how much of the internal memory that can be allocated to this part of the algorithm. Try to rearrange your algorithm so that the data you store externally only needs to be streamed through once, and the data you access more frequently is stored in FPGA internal memory.

Specifically also try to keep data  that has a random access pattern to internal memories (or caches for CPUs) while data that is sequentially read can be stored externally, and only scanned through once.

## Instantiation of the recommended implementation method in the reference platform 

This guideline is addressedin most of the use case implementations.

## Evaluation of the guideline in reference applications

Memory utilization and algorithm processing speed will be monitored and evaluated during the implementation phases.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%236)  

## Related guidelines
none  


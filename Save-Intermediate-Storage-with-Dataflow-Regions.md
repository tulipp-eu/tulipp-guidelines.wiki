## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 25 |
| Guideline Responsible (Name, Affiliation) | Asbjørn Djupdal, NTNU |
| Guideline Reviewer (Name, Affiliation) | Paul Rodriguez, HIPPEROS |
| Guideline Audience (Category) | System architect, application designer |
| Guideline Expertise (Category) | Toolchain designer |
| Guideline Keywords (Category) | Toolchain, FPGA, Code optimisation |

## Guideline advice

When writing HW modules using Xilinx HLS, a streaming architecture is
often the most efficient choice.

To avoid large intermediate buffers between sub-modules (which can
easily require more than can fit in the FPGA), use the DATAFLOW
pragma.  Performance will most likely also improve. 

## Insights that led to the guideline  
Experimentation with Xilinx HLS examples. 

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
Even though HLS gives the impression that any C code should work well,
it is crucial for performance that the designer thinks HW architecture
when designing.

One limitation of the FPGA compared to a CPU is available memory.
On-chip memory is usually very limited.  When designing a HW module
where one sub-module is calculating a large intermediate result
(e.g. a large image), and another sub-module continues on this
intermediate result, a dataflow architecture (with the DATAFLOW
pragma) will enable the sub-modules to run in parallel and reduce the
necessary intermediate storage to only a one-element FIFO
(e.g. holding a single pixel).

## Instantiation of the recommended implementation method in the reference platform  

The analysis tool includes special support for streaming applications.  Streaming applications can be optimised with help from the automatic design space exploration (DSE) feature of the analysis tool.  See section 2.3.1 in D4.4.  

## Evaluation of the guideline in reference applications

The LKOF image processing application will not fit in the FPGA fabric of the Zynq ultrascale if dataflow is not used.  Intermediate buffers will be too large for the internal FPGA BRAM. 

## References

* Xilinx UG902 (Vivado HLS)
* [Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2325)  

## Related guidelines
none  

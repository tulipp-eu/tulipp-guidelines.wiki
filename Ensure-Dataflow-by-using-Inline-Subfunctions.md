## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 32 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Audience (Category) | System architect |
| Guideline Expertise (Category) | **Not set** |
| Guideline Keywords (Category) | Code Optimization |

## Guideline advice  

Especially for smaller subfunctions, data streaming can become quite cumbersome. A simple alternative to ensure dataflow is to declare those functions as "inline".

## Insights that led to the guideline  

When trying to export code into subfunctions, the dataflow can be interrupted. Streaming the data in every function often comes with additional work.  Inline-Subfunctions propose a simple alternative for reducing the complexity of the code, making it more comprehensible while also ensuring dataflow.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  

If streaming data to a subfunction appears to be too complex, try using:
**`#pragma HLS INLINE`**

This removes the function as a separate entity in the hierarchy. After inlining, the function is dissolved into the calling function and no longer appears as a separate level of hierarchy in the RTL. In some cases, inlining a function allows operations within the function to be shared and optimized more effectively with surrounding operations.

_**However:**_
An inlined function cannot be shared. This can increase area required for implementing the RTL. The function also does not show up in the hierarchy of the HLS report.

For more information about inlining subfunctions see [SDx Pragma Reference Guide](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_2/ug1253-sdx-pragma-reference.pdf).

## Instantiation of the recommended implementation method in the reference platform  

Implementation Examples are provided in the referenced Guide above.

## Evaluation of the guideline in reference applications

While Implementing the SGM-Algorithm, inlining Subfunctions has been a solid method for exporting code into subroutines without hurting the pipeline. They can be used to help stucturizing the code.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2332)

## Related guidelines
none  
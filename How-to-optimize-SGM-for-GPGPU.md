## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 24 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Magnus Peterson, Synective Labs |
| Guideline Audience (Category) | Application developers, Toolchain designers |
| Guideline Expertise (Category) | Application developers, Toolchain designers |
| Guideline Keywords (Category) | code optimization, SGM, GPGPU |

## Guideline advice
In order to efficiently map the path aggregation of the semi-global-matching (SGM) [[[1]|How-to-optimize-sgm-for-GPGPU#literature]] optimization onto massively parallel hardware, such as GPUs, partition the aggregation into small kernels. Each kernel should operate on a locally constrained subsets of data.  This enables the GPGPU driver to distribute the processing onto the large number of processing units inherent to modern GPUs, alleviating the SIMD paradigm of GPU programming.

## Insights that led to the guideline  
Implementing the algorithm for GPGPU requires a paradigm shift with respect to the path aggregation of the SGM optimization. A recursive path traversal starting from each pixel, for which the disparity is to be estimated, is very inefficient for massively parallel architectures. This is due to the fact that the image data is not accessed in a contiguous manner, making hardware optimizations very difficult. A redesign of the algorithm is required, [[removing the recursion in the path traversal|Remove-recursion-when-aiming-to-parallelize-code]].

Furthermore, each aggregation path only uses a locally constrained subset of data, i.e. the aggregated cost on the path itself. Hence, each aggregation path can run in parallel on different processing units

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
Implement separate kernels for each path direction of the aggregation and instantiate each kernel with the number of paths which are to run for the given path direction.

## Instantiation of the recommended implementation method in the reference platform  
Instantiation as part of GPGPU implementation of the UAV-Use-Case.

## Evaluation of the guideline in reference applications
TBD

## References
<a name="Hirschmueller2008">[1]</a> Hrischmueller, H., "Stereo Processing by Semi-Global Matching and Mutual Information",
Transactions on Pattern Analysis and Machine Intelligence (TPAMI), IEEE, vol. 30, pp. 328-341, 2008.

[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2324)  

## Related guidelines
[[Remove recursion when aiming to parallelize code|Remove-recursion-when-aiming-to-parallelize-code]]

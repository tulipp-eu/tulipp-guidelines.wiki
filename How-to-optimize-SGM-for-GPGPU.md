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

As a more generic view, this recommendation explains, through an example, how to modify an algorithm so that it will benefit from the underlying hardware. 

## Instantiation of the recommended implementation method in the reference platform  
As a recommended implementation method, the algorithm is almost always develop without any knowledge of the final target used in the product. As the algorithm is often developed using high abstraction languages like Matlab or relying on state-of-the-art libraries like openCV, there is always a necessary step for the adaptation of that algorithm to the selected chip that will run it on the embedded system.

During this implementation, it often occurs that the algorithm needs to be adapted to use the full performance offered by this embedded target, depending on the accelerators available on the target. Therefore the first step is to understand the architecture of the accelerator (in this example a GPGPU with SIMD behaviour) and to reshape the code to cope with the architecture. Here it was necessary to cut the dependency between the data to allow the GPGPU to execute several instances of the same thread in parallel on different data.

## Evaluation of the guideline in reference applications
The instantiation of this guideline was part of the GPGPU implementation of the UAV use case.

## References
<a name="Hirschmueller2008">[1]</a> Hrischmueller, H., "Stereo Processing by Semi-Global Matching and Mutual Information",
Transactions on Pattern Analysis and Machine Intelligence (TPAMI), IEEE, vol. 30, pp. 328-341, 2008.

[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2324)  

## Related guidelines
[[Remove recursion when aiming to parallelize code|Remove-recursion-when-aiming-to-parallelize-code]]

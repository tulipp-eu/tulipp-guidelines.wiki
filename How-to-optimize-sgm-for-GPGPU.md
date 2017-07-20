# Guideline advice  
In order to efficiently map the path aggregation of the semi-global-matching (SGM) [[[1]|How-to-optimize-sgm-for-GPGPU#literature]] optimization onto massively parallel hardware, such as GPUs, partition the aggregation into small kernels. Each kernel should operate on a locally constrained subsets of data.  This enables the GPGPU driver to distribute the processing onto the large number of processing units inherent to modern GPUs, alleviating the SIMD paradigm of GPU programming.


# Category of the guideline
code optimization, SGM, GPGPU

# Insights that led to the guideline  
Implementing the algorithm for GPGPU requires a paradigm shift with respect to the path aggregation of the SGM optimization. A recursive path traversal starting from each pixel for which the disparity is to be estimated is very inefficient for massively parallel architectures, as the image data is not accessed in a contiguous manner, making hardware optimizations very difficult.


# Recommended implementation method of the guideline along with a solid motivation for the recommendation  
TBD

# Instantiation of the recommended implementation method in the reference platform  
TBD

# Evaluation of the guideline in reference applications
TBD

# Related guidelines
[[Remove recursion when aiming to parallelize code|Remove-recursion-when-aiming-to-parallelize-code]]

# Literature
<a name="Hirschmueller2008">[1]</a> Hrischmueller, H., "Stereo Processing by Semi-Global Matching and Mutual Information",
Transactions on Pattern Analysis and Machine Intelligence (TPAMI), IEEE, vol. 30, pp. 328-341, 2008.

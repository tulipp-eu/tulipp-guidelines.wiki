# Guideline advice
In order to efficiently map the stereo algorithm based on semi-global-matching (SGM), partition the algorithm into small kernels that operate on a locally constrained subset of data. This enables the GPGPU driver to distribute the processing onto the large number of processing units inherent to modern GPUs, alleviating the SIMD paradigm of GPU programming. 

# Category of the guideline  
Optimizing image processing algorithms, GPGPU

# Insights that led to the guideline  
Implementing the algorithm for GPGPU requires a paradigm shift with respect to the path aggregation of the SGM optimization. A recursive path traversal starting from each pixel for which the disparity is to be estimated is very inefficient for massively parallel architectures, as the image data is not accessed in a contiguous manner, making hardware optimizations very difficult.

# Recommended implementation method of the guideline along with a solid motivation for the recommendation  
# Instantiation of the recommended implementation method in the reference platform  
# Evaluation of the guideline in reference applications
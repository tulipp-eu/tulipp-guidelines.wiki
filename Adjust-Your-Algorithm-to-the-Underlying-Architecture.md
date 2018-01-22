# Guideline advice

Adjust your algorithm to the underlining architecture. Not all algorithms are out of the box suitable for all kinds of accelerators (eg. FPGA or GPU). Algorithms that allow stream processing are more appropriate for FPGAs, while algorithms that require random access to memory should preferably be ported onto a GPU. Find a way to optimize and tailor your algorithm to meet the strengths of the chosen architecture.

# Audience of the guideline

Application developers; System architects

# Author and guideline responsible

???

# Guideline reviewers

???

# Insights that led to the guideline

![Illustration of the concentric optimization paths of the semi-global-matching algorithm](https://github.com/tulipp-eu/tulipp-guidelines/wiki/images/semi-global-matching.png)

Initially the algorithm for semi-global-matching (SGM) optimization [1], which is used for the stereo processing in the UAV use-case, was designed for random access of the image data. As depicted in the above figure the algorithm optimizes the result for each pixel along numerous concentric paths. This requires multiple, unordered access to image data and is thus not straight away suitable for the streaming processing of FPGAs.

**References**
1. H. Hirschmueller, Accurate and efficient stereo processing by semi-global matching and mutual information, in IEEE Computer Society Conference on Computer Vision and Pattern Recognition (CVPR), 2005. 

# Recommended implementation method of the guideline along with a solid motivation for the recommendation

A literature survey on adaptations of the SGM algorithm to different architectures yield helpful insights for implementation of the algorithm for the UAV use-case. An extensive list of the survey is given in Appendix A. Note that a reduction of the algorithms complexity, in order to adjust it to the underlining Hardware, might reduce its accuracy.

**FPGA**
1. FPGAs yield best performance per power.
2. In order to utilize the streaming characteristics of FPGAs, the aggregation paths should be restricted to the already processed pixels, i.e. 4-5 paths (upper left, upper, upper right, left and current pixel). This reduces complexity and accuracy of the algorithm, but increases computational speed significantly.
3. FPGAs have limited (fast) memory compared to CPU and GPGPU. Take care of memory consumption! 
4. Power consumption of FPGAs depend on used frame rate and clock frequency. This allows meeting specific requirements, e.g. less power consumption with reduced temporal resolution, without changing the algorithm.

![8 path aggegation vs. 4 path aggregation](https://github.com/tulipp-eu/tulipp-guidelines/wiki/images/sgm-path-aggregation.png)

**GPU**
1. GPU allows computing the SGM algorithm massively parallelized without larger changes to the algorithm.
2. Earlier papers used OpenGL. This seems to be not an efficient option anymore, since CUDA was release in 2007. 
3. Power consumption higher compared to FPGA

**CPU**
1. Different approaches for optimizations. In general reduction of complexity of the algorithm without specific adaptations to hardware components

# Instantiation of the recommended implementation method in the reference platform

Instantiation of the recommended implementation methog (based on GPGPU) can be done in the next generations of Tulipp reference platform only, because in first instantiations no GPU will be available. 

# Evaluation of the guideline in reference applications

Evaluation of the guideline in the reference alpplication is planned while the Tulipp project.
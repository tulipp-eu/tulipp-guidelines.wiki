## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 1 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Lester Kalms, TUD |
| Guideline Audience (Category) | Application developers, System architect |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | TBD |

## Guideline advice

Adjust your algorithm to the underlining architecture. Not all algorithms are out of the box suitable for all kinds of accelerators (eg. FPGA or GPU). Algorithms that allow stream processing are more appropriate for FPGAs, while algorithms that require random access to memory should preferably be ported onto a GPU. Find a way to optimize and tailor your algorithm to meet the strengths of the chosen architecture.

## Insights that led to the guideline

![Illustration of the concentric optimization paths of the semi-global-matching algorithm](https://github.com/tulipp-eu/tulipp-guidelines/wiki/images/semi-global-matching.png)

Initially the algorithm for semi-global-matching (SGM) optimization [1], which is used for the stereo processing in the UAV use-case, was designed for random access of the image data. As depicted in the above figure the algorithm optimizes the result for each pixel along numerous concentric paths. This requires multiple, unordered access to image data and is thus not straight away suitable for the streaming processing of FPGAs.

**References**
1. H. Hirschmueller, Accurate and efficient stereo processing by semi-global matching and mutual information, in IEEE Computer Society Conference on Computer Vision and Pattern Recognition (CVPR), 2005.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

**FPGA**
1. FPGAs yield best performance per power.
2. FPGAs have limited (fast) memory compared to CPU and GPGPU. Take care of memory consumption!
3. Power consumption of FPGAs depends on used frame rate and clock frequency. This allows meeting specific requirements, e.g. less power consumption with reduced temporal resolution, without changing the algorithm.

**GPU**
1. GPUs are more flexibile than FPGAs
2. GPGPU can be achieved by utilizing libraries such as OpenCL or CUDA.
3. Power consumption higher compared to FPGA

**CPU**
1. Different approaches for optimizations. In general reduction of complexity of the algorithm without specific adaptations to hardware components

## Instantiation of the recommended implementation method in the reference platform

A literature survey on adaptations of the SGM algorithm to different architectures yields helpful insights for implementation of the algorithm for the UAV use-case. An extensive list of the survey is given in Appendix A. Note that a reduction of the algorithms complexity, in order to adjust it to the underlining Hardware, might reduce its accuracy.

**FPGA**
In order to utilize the streaming characteristics of FPGAs, the aggregation paths should be restricted to the already processed pixels, i.e. 4-5 paths (upper left, upper, upper right, left and current pixel). This reduces complexity and accuracy of the algorithm, but increases computational speed significantly.

![8 paths aggregation vs. 4 paths aggregation](https://github.com/tulipp-eu/tulipp-guidelines/wiki/images/sgm-path-aggregation.png)

**GPU**
GPU allows computing the SGM algorithm massively parallelized without larger changes to the algorithm.

## Evaluation of the guideline in reference applications

Evaluation of the guideline in the reference application is planned during the Tulipp project.
## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2311)  

## Related guidelines
none  

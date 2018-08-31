## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 1 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Lester Kalms, TUD |
| Guideline Audience (Category) | Application developers, System architect |
| Guideline Expertise (Category) | Application Developers |
| Guideline Keywords (Category) | Code Optimisation, FPGA, GPU |

## Guideline advice

Adjust your algorithm to the underlining architecture. Not all algorithms are out of the box suitable for all kinds of accelerators (e.g. FPGA or GPU). Algorithms that allow stream processing are more appropriate for FPGAs, while algorithms that require random access to memory should preferably be ported onto a GPU. Optimize and tailor your algorithm to meet the strengths of the chosen architecture.

## Insights that led to the guideline

![Illustration of the concentric optimization paths of the semi-global-matching algorithm](https://github.com/tulipp-eu/tulipp-guidelines/wiki/images/semi-global-matching.png)  
<i>Figure 1: Illustration of the concentric optimization paths of the semi-global-matching algorithm. [1]</i>

The semi-global-matching (SGM) aglorithm [1], which is used as part the stereo processing in the UAV use-case, is initially proposed to optimze the disparity value for a given pixel ```p``` in the disparity map along concentric paths over the whole image (cf. Figure 1). This strategy requires access to the whole image data for each pixel ```p```. While such an access pattern is no restriction for the use of general purpose computation on a GPU (GPGPU), it is, at least in its initial formulation, inappropriate for streamed processing on FPGAs.

However, multiple studies ([2]-[6]) have shown that the optimization strategy can be adjusted in order to facilitate the processing of the input data in a streamed manner.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

The different architectures have different strengths. Their suitability greatly depends on the needs:

**FPGA**
1. FPGAs yield best performance-per-watt. However, the development of algorithms for FPGAs is cumbersome and require a high level of expert knowledge.
2. FPGAs have limited memory compared to a CPU and a GPU. Hence, not ideal for algorithms that require alot of memory!
3. Power consumption of FPGAs depends on used clock frequency. This allows meeting specific requirements without changing the algorithm, e.g. less power consumption by reducing the frame rate.

**GPU**
1. GPUs are more flexible  than FPGAs in the choice of parameters during runtime and the kernel execusion.
2. General pupose computation on a GPU (GPGPU) is easily achieved by utilizing APIs such as OpenCL or CUDA.

## Instantiation of the recommended implementation method in the reference platform

A literature survey on adaptations of the SGM algorithm to different architectures yields helpful insights for implementation of the algorithm for the UAV use-case. A List of appropriate literature can be found in [References](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Adjust-Your-Algorithm-to-the-Underlying-Architecture#references). Note that a reduction of the algorithms complexity, in order to adjust it to the underlining Hardware, might reduce its accuracy.

**FPGA**
In order to utilize the streaming characteristics of FPGAs, the aggregation paths should be restricted to the already processed pixels, i.e. 4 paths (upper left, upper, upper right, left and current pixel). While the use of eight paths require full image access for each pixel being aggre gated, the use of only four paths can efficiently be computed while streaming the pixel data and accumulating previously computed costs (cf. light blue pixels in Figure 2). This reduces complexity and accuracy of the algorithm, but increases computational speed significantly. Studies done in [2] show that a reduction from eight to four paths lead to a loss in accuracy of 1.7%.

![8 paths aggregation vs. 4 paths aggregation](https://github.com/tulipp-eu/tulipp-guidelines/wiki/images/sgm-path-aggregation.png)  
<i>Figure 2: 8 paths aggregation vs. 4 paths aggregation.</i>

**GPU**
General purpose computation on a GPU (GPGPU) allows for a massively parallelized computation of the SGM algorithm without major changes to the stategy of the algorithm. However, independent processing steps are to be identified in order to optimaly parallelize the algorithm.

## Evaluation of the guideline in reference applications

Evaluation of the guideline is done as part of the UAV use case.

## References

[1] Hirschmueller H. Stereo processing by semiglobal matching and mutual information. <i>IEEE Transactions on Pattern Analysis and Machine Intelligence</i>, 30(2), pp. 328-341, 2008.

[2] Banz, C., Hesselbarth, S., Flatt, H., Blume, H. and Pirsch, P. Real-time stereo vision system using semi-global matching disparity estimation: Architecture and fpga-
implementation. In: <i>Proc. International Conference on Embedded Computer Systems</i>, pp. 93–101, 2010.

[3] Barry, A. J., Oleynikova, H., Honegger, D., Pollefeys, M. and Tedrake, R. Fpga vs pushbroom stereo vision for UAVs. In: <i>IROS Workshop on Vision-based Control and Navigation of Small Lightweight UAVs</i>, 2015.

[4] Hofmann, J., Korinth, J. and Koch, A. A scalable high-performance hardware architecture for real-time stereo vision by semi-global matching. In: <i>Proc. IEEE Conference on Computer Vision and Pattern Recognition Workshops</i>, pp. 27–35, 2016.

[5] Li, Y., Li, Z., Yang, C., Zhong, W. and Chen, S. High throughput hardware architecture for accurate semi-global matching. <i>Integration</i>, 2017.

[6] Spangenberg, R., Langner, T., Adfeldt, S. and Rojas, R. Large scale semi-global matching on the CPU. In: <i>Proc. IEEE Intelligent Vehicles Symposium</i>, pp. 195–201, 2014.

[7] Banz, C., Blume, H. and Pirsch, P. Real-time semi-global matching disparity estimation on the GPU. In: <i>Proc. IEEE International Conference on Computer Vision Workshops</i>, pp. 514–521, 2011.

[8] Gehrig, S. K. and Rabe, C. Real-time semi-global matching on the CPU. In: <i>Proc. IEEE Conference on Computer Vision and Pattern Recognition Workshops</i>, pp. 85–92, 2010.

[9] Haller, I. and Nedevschi, S. GPU optimization of the sgm stereo algorithm. In: <i>Proc. IEEE International Conference on Intelligent Computer Communication and Processing</i>,
pp. 197–202, 2010.


[Guideline Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%231)

## Related guidelines
- [How to optimize SGM for GPGPU](https://github.com/tulipp-eu/tulipp-guidelines/wiki/How-to-optimize-SGM-for-GPGPU)
- [Remove recursion when aiming to parallelize code](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Remove-recursion-when-aiming-to-parallelize-code)

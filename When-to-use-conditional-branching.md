## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 26 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Hardware designers, System architects |
| Guideline Keywords (Category) | Code optimization, GPU, FPGA |

## Guideline advice
Conditional branching such as if-then-else is vital to most image processing applications, e.g. finding maximum similarity between pixels. While conditional branching is cheap on CPUs and FPGAs, it is to be used with caution when optimizing code for parallel GPGPU.

## Insights that led to the guideline  
CPUs are designed for general purpose processing and are equipped with optimization strategies such as branch prediction which allow a fast response to conditional input. In order to achieve parallel processing on CPUs the programmer instantiates different threads and processes which can run concurrently on the different processing cores. The scheduler of the CPU is free to pause the processing of certain threads in order to react to important interrupts and inputs. Hence, it is not guaranteed that all threads will run synchronously. Furthermore, due to its flexibility, the CPU, unlike GPUs, is able to only process the branch for which the conditional directive resolved to true.

FPGAs can also cope well with conditional branching, as HLS will create different paths for each conditional branch. The use of conditional branching is therefore very cheap when programming FPGA with the help of HLS.

In order to achieve great parallelism and high data throughput, GPGPUs run numerous (>100) kernels on a large number of processing units. The key aspect of this processing is that each instantiation of the kernel is performing the same processing but on different subsets of data. GPGPU vendors call this paradigm Single-Instruction-Multiple-Threads (SIMT) which is similar to Single-Instruction-Multiple-Data (SIMD). This SIMT processing requires that all kernel instances run synchronously. This means that when kernels have conditional branching, all branches are evaluated and processed in order to keep the threads from diverging. At the end the result of the particular branch is chosen for which the conditional expression resulted in true. Hence, conditional branching with large bodies to save processing time is to be avoided, as all branches will be processed anyway. See [[[1]|when-to-use-conditional-branching#literature]] for more information.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
When optimizing code for GPGPUs try to use loops instead of if-then-else branches. Try to minimize conditional branching to inline conditionals such as: `Variable_A = (Condition_for_A) ? Variable_B : Variable_C;`

## Instantiation of the recommended implementation method in the reference platform  
Instantiation as part of GPGPU implementation of the UAV-Use-Case.

## Evaluation of the guideline in reference applications
TBD

## References
[1] "CUDA C Programming Guide", Nvidia, 2017. <a href=http://docs.nvidia.com/cuda/pdf/CUDA_C_Programming_Guide.pdf>\[pdf\]</a>  
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2326)  

## Related guidelines
none  

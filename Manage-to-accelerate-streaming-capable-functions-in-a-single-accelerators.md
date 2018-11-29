## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 14 |
| Guideline Responsible (Name, Affiliation) | Lester Kalms, TUD |
| Guideline Reviewer (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Toolchain designers |
| Guideline Keywords (Category) | Energy efficiency, Code optimization, FPGA |

## Guideline advice  
Fuse as much streaming capable functions into a single accelerator as possible, to reduce the resource and latency overhead.

## Insights that led to the guideline  
Streaming between functions reduces the memory bandwidth consumption and decreases the computation time for applications implemented of FPGAs.
One approach is to implement an accelerator for each function of an application and let the tool handle the dependencies.
The problem is that this adds unnecessary resources to the design, which are needed to connect each function to the surrounding system.
This problem can be solved by connecting the functions within a single accelerator using loop/function level parallelism and a FIFO.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
The different functions are designed to be streaming capable using the DATFLOW pragma and can be connected to each other with a FIFO. The following code example shows how to connect the streaming capable functions func1 and func2.

<pre><code>void func0(int *input, int *output) 
{
    static int buffer[PIXELS];
#pragma HLS STREAM variable = buffer depth = 512

#pragma HLS DATAFLOW
    func1 (input, buffer);
    func2(buffer, output);
}
</code></pre>

## Instantiation of the recommended implementation method in the reference platform  
A more precise example is provided in the Image Processing Library (IPL), which uses the same methodology as in the example above. In the main.cpp file there is a function called "hwTestExampleApplication".

## Evaluation of the guideline in reference applications
We compared the off-chip and on-chip method with each other using the Image Processing Library for the example described above. For evaluation, we used the estimation results of the SDSoC tool using the zcu102 for 1080p images.

| Item | Value | 
| --- | --- | 
| Guideline Number | 14 |
| Guideline Responsible (Name, Affiliation) | Lester Kalms, TUD |
| Guideline Reviewer (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Toolchain designers |
| Guideline Keywords (Category) | Energy efficiency, Code optimization, FPGA |

| Resource       | On-Chip | Off-Chip |
| --- | --- | 
| DSP            |       2 |        2 |
| BRAM           |      19 |       50 |
| LUT            |   12258 |    28846 |
| FF             |   13176 |    34851 |
| Estimated Time | 23.6 ms |    93 ms |

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2314)  

## Related guidelines
none  

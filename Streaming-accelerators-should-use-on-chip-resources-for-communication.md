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
Exchange data between streaming capable functions via on-chip resources by fusing the functions into one single accelerator if possible.

## Insights that led to the guideline  
There are different possibilities to communicate data between streaming capable functions. The first method would be to exchange data via main memory. This creates resource overhead, due to additional interfaces, DMAs and interconnection networks. Furthermore, the communication increases the latency and the bandwidth utilization. A second method takles these issues by streaming the data between two seperate accelerators. This can either be done in the Vivado block design or by automatized by the SDSoC tool. The last method would optimize this by implementing both functions into one accelerator, which would further reduce additional hardware resources needed for the communication and integration of both functions. Additionally, it is faster to implement the last method.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
The different functions are designed to be streaming capable using the DATFLOW pragma and can be connected to each other with a FIFO. The following code example shows how to connect the streaming capable functions func1 and func2.

<pre><code>void ExampleApplication(vx_uint8 *input, vx_uint8 *output) 
{
    static vx_uint8 lx[PIXELS_FHD];
#pragma HLS STREAM variable = lx depth = 512
    static vx_uint8 ly[PIXELS_FHD];
#pragma HLS STREAM variable = ly depth = 512

#pragma HLS DATAFLOW
    Scharr3x3<...>(input, lx, ly);
    Magnitude<...>(lx, ly, output);
}
</code></pre>

## Instantiation of the recommended implementation method in the reference platform  
A more precise example is provided in the Image Processing Library (IPL), which uses the same methodology as in the example above. In the main.cpp file there is a function called "hwTestExampleApplication".

## Evaluation of the guideline in reference applications
We compared the off-chip and on-chip method with each other using the Image Processing Library for the example described above. For evaluation, we used the estimation results of the SDSoC tool using the zcu102 for 1080p images.

| Resource | On-Chip | Off-Chip |
| --- | --- | --- |
| DSP | 2 | 2 |
| BRAM | 19 | 50 |
| LUT | 12258 | 29024 |
| FF | 13176 | 35556 |
| Estimated Time | 23.6 ms | 66.2 ms |

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2314)  

## Related guidelines
none  

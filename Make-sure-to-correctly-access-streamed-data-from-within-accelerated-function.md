## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 21 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Application developers |
| Guideline Keywords (Category) | Code optimisation, FPGA |

## Guideline advice  
When using streamed data as in or output to a hardware accelerated function, it is important to perform the correct number of a read/write operation, in order to avoid a buffer overflow. Conditional access to streamed data (less number of read operation than data available) is not allowed and will lead to undesired behaviour, such as a buffer overflow of the FIFO buffer.

## Insights that led to the guideline  
The stereo algorithm for the UAV use case requires a simultaneous input of two images. In order to test whether the input images were captured correctly a debug output was generated in which upper half of the left image and the lower half of the right image were displayed simultaneously on the screen.

The image data is streamed into the accelerated function. Initially the appropriate data stream was accessed conditionally depending on the current row index. Executing the code with synthesized HW functions led to a failure of the program, as not all image data was read from the input stream, resulting in a buffer overflow.

The remedial action is to access all input data within each loop iteration and perform a conditional variable selection.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
Example:
```
func(unsigned char* in_left, unsigned char* in_right, unsigned char* out)
{
  int x, y;
  for(y = 0; y < IMG_HEIGHT; y++)
  {
    for(x = 0; x < IMG_WIDTH; x++)
    {
       unsigned char px;

       // wrong access --> buffer overflow
       if(y < (IMG_HEIGHT / 2) )
         px = in_left[y * IMG_WIDTH + x];
       else
         px = in_right[y * IMG_WIDTH + x];


      out[y * IMG_WIDTH + x] = px;
    }
  }
}
```
Becomes:
```
func(unsigned char* in_left, unsigned char* in_right, unsigned char* out)
{
  int x, y;
  for(y = 0; y < IMG_HEIGHT; y++)
  {
    for(x = 0; x < IMG_WIDTH; x++)
    {
       unsigned char px_l, px_r, px_out;

       // correct access
       px_l = in_left[y * IMG_WIDTH + x];
       px_r = in_right[y * IMG_WIDTH + x];

       if(y < (IMG_HEIGHT / 2) )
         px_out = px_l;
       else
         px_out = px_r;

      out[y * IMG_WIDTH + x] = px_out;
    }
  }
}
```
## Instantiation of the recommended implementation method in the reference platform  
Instantiation as part of the uav use case.

## Evaluation of the guideline in reference applications
Even though the examples above deals with a test case to debug whether the input images are captured correctly, conditional access to data streams is done multiple times in the implementation of the uav use case.

In most cases some data of the input streams need to be buffered (either within a seperate buffer or within a FIFO that is large enough), as the data is required in later loop iterations.

## References
[1] [Vivado HLS User Guide](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2014_1/ug902-vivado-high-level-synthesis.pdf)

[Guideline Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2321)  

## Related guidelines
none  

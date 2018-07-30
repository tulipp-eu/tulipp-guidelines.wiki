## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 21 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Audience (Category) | Application developers, System architect |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | code optimization, FPGA design, HLS |

## Guideline advice  
When using streamed data as in/output to a hardware accelerated function, it is important to perform a read/write operation in each loop operation. No conditional access to the streamed data is allowed.

## Insights that led to the guideline  
The stereo algorithm for the UAV use case requires a simultaneous input of two images. A first test, was to load two images and display the upper half of the left image and the lower half of the right image simultaneously. The data of the input images was streamed into the accelerated function and accessed conditionally depending on the current row index. Executing the code with synthesized HW functions only showed a black screen, as the board didn't start up properly. Remedy was to access all input data within each loop iteration and perform a conditional variable selection.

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

       // wrong access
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
Evaluation as sandbox test application

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2321)  

## Related guidelines
none  

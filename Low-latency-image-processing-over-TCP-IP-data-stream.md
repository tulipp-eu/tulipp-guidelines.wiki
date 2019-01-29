## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 30 |
| Guideline Responsible (Name, Affiliation) | Alvin Sashala Naik, Thales |
| Guideline Reviewer (Name, Affiliation) | Paul Rodriguez, HIPPEROS |
| Guideline Audience (Category) | System architect |
| Guideline Expertise (Category) | Application developers, System architect |
| Guideline Keywords (Category) | TCP/IP, Gstreamer, OpenCV, FFMPEG |

## Guideline advice

Use Real-time IP stream for sensor input and image processing rather than too generic libraries.

## Insights that led to the guideline

Integration constraints from Thales Electron Devices (TED) to provide short (<70ms) and guaranteed latency between the image capture and its display.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  

OpenCV structures aren't a good fit for real-time image processing over RTSP protocol (definitely not for real time critical applications). 
The best approach that would provide better configuration is running a GStreamer library pipeline through OpenVX/CUDA (with zero-copy) processing pipe and outputting the stream using GStreamer again. 
More importantly, one can use circular buffers which can be flushed every time and request the latest frame in the best approach. 
Therefore RTSP or MJPEG is not particularly helpful for hard real-time applications such as for medical imaging that require very strong control on the latency.

## Instantiation of the recommended implementation method in the reference platform  

Implement different pipelines using Gstreamer (one for HMDI display and another for storage on disk) over the RTSP stream. Perform image processing using OpenVX for zero-copy and low-latency.

## Evaluation of the guideline in reference applications



## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2330)  

## Related guidelines
none  

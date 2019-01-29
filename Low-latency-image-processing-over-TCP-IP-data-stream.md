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

Use low-latency IP stream for sensor input and image processing rather than too generic libraries.

## Insights that led to the guideline

Integration constraints from Thales Electron Devices (TED) to provide short (<70ms) and guaranteed latency between the image capture and its display.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  

OpenCV structures aren't a good fit for real-time image processing over RTSP protocol (definitely not for real time critical applications). 
The best approach that would provide better configuration is running a GStreamer library pipeline through OpenVX/CUDA (with zero-copy) processing pipe and outputting the stream using GStreamer again. 
More importantly, one can use circular buffers which can be flushed every time and request the latest frame in the best approach. 
Therefore RTSP or MJPEG are not particularly helpful for hard real-time applications such as for medical imaging that require very strong control on the latency.

## Instantiation of the recommended implementation method in the reference platform  

Implement different pipelines using Gstreamer or any low-latency protocols (e.g. one for the display and another from the sensor). 
To keep benefit from a low-latency streaming protocol, it will be necessary to perform image processing using zero-copy libraries such as OpenVX.

## Evaluation of the guideline in reference applications

This guideline is not actually used in the medical use case of the project while it is using the SD-card as the input and the HDMI as the output, but it is used for the final product receiving images from express PCI and sending the processed images over GigE Vision.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2330)  

## Related guidelines
none  

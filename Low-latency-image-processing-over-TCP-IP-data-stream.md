# Guideline advice 

Real-time IP stream for sensor input and image processing

# Category of the guideline, keywords
- TCP/IP
- Gstreamer
- OpenCV
- FFMPEG

# Audience of the guideline
- OS designers
- System architect

# Author and guideline responsible
- Alvin Sashala Naik (THL)

# Guideline reviewers
- Antonio Paolillo (HIP)

# Insights that led to the guideline

Integration constraints from Thales Electron Devices (TED)

# Recommended implementation method of the guideline along with a solid motivation for the recommendation  

OpenCV structures aren't a good fit for real-time image processing over RTSP protocol (definitely not for real time critical applications). The best approach that would provide better configuration is running a GStreamer library pipeline through OpenVX/CUDA (with zero-copy) processing pipe and outputting the stream using GStreamer again. More importantly, one can use circular buffers which can be flushed every time and request the latest frame in the best approach. RTSP or MJPEG is not particularly helpful for hard real-time applications such as for medical imaging.

# Instantiation of the recommended implementation method in the reference platform  

Implement different pipelines using Gstreamer (one for HMDI display and another for storage on disk) over the RTSP stream. Perform image processing using OpenVX for zero-copy and low-latency.

# Evaluation of the guideline in reference applications

TBD

# References
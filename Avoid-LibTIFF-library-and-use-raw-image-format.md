# Guideline advice
Avoid LibTIFF library and use raw image format

# Category of the guideline 
Image decompression libraries, hardware optimisation, cross-compilation

# Insights that led to the guideline
Difficulties to integrate libtiff library to image compression and decompression for RTOS or bare metal implementation

# Recommended implementation method of the guideline along with a solid motivation for the recommendation

During developement phase, convert manually all test images in Tiff format into PPM images or hexdump format to avoid dependency issues during cross-compilation for RTOS implementations.  When testing the algorithm on a live image sensor, discard heavily opencv-dependent libraries and work on the raw data flow from the image sensor. 
Use C programming language so as to work according to Kahn Process Networks programming rules.

# Instantiation of the recommended implementation method in the reference platform

TBD

# Evaluation of the guideline in reference applications
TBD
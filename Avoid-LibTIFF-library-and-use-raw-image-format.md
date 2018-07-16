# Guideline advice
Avoid LibTIFF library and use raw image format

# Category of the guideline, keywords
- Image decompression libraries
- hardware optimisation
- cross-compilation

# Audience of the guideline
- Application developers

# Author and guideline responsible
- Alvin Sashala Naik (THL)

# Guideline reviewers
- Michael Grinberg (FHG)

# Insights that led to the guideline
Difficulties to integrate LibTIFF library to image compression and decompression for RTOS or bare metal implementation

# Recommended implementation method of the guideline along with a solid motivation for the recommendation

During development phase, convert manually all test images in Tiff format into either PPM/PGM images or hexdump format to avoid dependency issues during cross-compilation for RTOS implementations.  

# Instantiation of the recommended implementation method in the reference platform

When testing the algorithm on a live image sensor, discard heavily openCV-dependent libraries and work on the raw data flow from the image sensor. Use C programming language so as to work according to Kahn Process Network programming rules.

# Evaluation of the guideline in reference applications
TBD

# References
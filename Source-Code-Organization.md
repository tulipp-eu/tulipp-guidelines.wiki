# Guideline advice  

In projects involving both SW and HW, it is wise to consider how the code
is organized into different source files.  Done correctly, the build
process will be much faster. 

# Category of the guideline, keywords
- Toolchain

# Audience of the guideline
- Toolchain designers

# Author and guideline responsible
- Asbjørn Djupdal (NTNU)

# Guideline reviewers
- Ahmed Sadek  (TUD)

# Insights that led to the guideline  

It is common practice to organize source files according to
functionality, and the HLS capabilities of SDSoC suggests that this is
acceptable.  However, rebuild times will really suffer if done without
care.

# Recommended implementation method of the guideline along with a solid motivation for the recommendation  

Normal source code conventions still applies, but an additional convention
should be adopted: Put HLS code into source files of their own.  This means
both HW accelerated functions and code that directly calls these functions.

The motivation is that the HLS tool will require a rebuild of the FPGA
bitfile every time source files with HLS code are touched.  This is very
time consuming.  By organizing the source files correctly, changes to the
SW portion of the application will only require a recompile of the ELF
file, which is usually very fast compared to rebuilding the bitfile.

# Instantiation of the recommended implementation method in the reference platform  

Example applications follow this guideline. 

# Evaluation of the guideline in reference applications

# References

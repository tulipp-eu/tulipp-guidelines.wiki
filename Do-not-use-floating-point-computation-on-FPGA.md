# Guideline advice  
Using floating point computation in FPGAs requires multiple loop iterations for basic arithmetic operations. Hence, in order to achieve high data throughput try to avoid floating point operations.

# Category of the guideline, keywords
- code optimization
- FPGA
- HLS

# Audience of the guideline
- System architect

# Author and guideline responsible
- Boitumelo Ruf (FHG)

# Guideline reviewers
- Magnus Jahre (NTNU)

# Insights that led to the guideline  
Using floating point penalties in the Semi-Global-Matching (SGM) algorithm led to low throughput, as HLS cores could not be pipelined, due to conversion from floating point to signed/unsigned.

# Recommended implementation method of the guideline along with a solid motivation for the recommendation  
Avoid floating point operations if possible.

# Instantiation of the recommended implementation method in the reference platform  
Instantiation as part of FPGA implementation of the UAV-Use-Case.

# Evaluation of the guideline in reference applications
TBD

# References

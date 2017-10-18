# Guideline advice

Integrate Convolutional Neural Networks in low-power embedded computer vision with hard real-time constraints
  
# Category of the guideline 

Neural Networks, Computer vision, Deep-learning

# Insights that led to the guideline  

Barriers to implement computationally intensive deep learning algorithms in low-power embedded system-on-chips considering hard real-time constraints

# Recommended implementation method of the guideline along with a solid motivation for the recommendation  

1. Reduce neural network weights to the order of kilobytes so that they fit into the SRAM memory (use lower than INT8 precision)
2. Network Pruning so as to make your neural network as most efficient as possible (up to 90% pruning possible and needed)

# Instantiation of the recommended implementation method in the reference platform  

TBD

# Evaluation of the guideline in reference applications

TBD
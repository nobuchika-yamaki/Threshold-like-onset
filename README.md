This repository provides a minimal dynamical framework and simulation code(revised code) to demonstrate how abrupt, threshold-like reorganization emerges from continuous structural drift within a fold-type slow–fast feedback system. It explores the principle that sudden behavioral transitions do not require discrete switching mechanisms but arise naturally when slow internal adaptation drives a system toward a geometric fold instability.

Key Features and Analysis

Identification of Minimal Ingredients: The code implements and tests the three essential components for compressed onset: fold-type nonlinearity, slow structural drift, and a readout that preserves fast transitions.

Dissociation of Timing and Geometry: The simulation demonstrates that the onset time t 
on
​	
  is linearly controlled by the initial distance to the fold ∣α 
0
​	
 ∣, while the transition sharpness is governed by the drift rate ϵ.

2D Slow–Fast Implementation: The model incorporates phase dynamics, angular velocity fluctuations (Ornstein-Uhlenbeck process), and delayed feedback to analyze the recoverability boundary.

Analytical Validation: It provides tools to compare simulated critical delays τ 
c
​	
  against the theoretical linear stability bound π/2K 
∗
 .

Ablation Analysis: Included scripts allow for the removal of key dynamical ingredients to observe how threshold-like behavior reverts to gradual transitions.

This project links gradual microscopic plasticity to macroscopically abrupt reorganization, offering a principled basis for interpreting "breakthrough" phenomena in adaptive and neural systems.

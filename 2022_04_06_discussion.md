**Objectives and status of the current working group:**

- Goal: create a classifier with 3 classes `signal` `noise` `glitch` to classify data within these classes

- The method used: 
  - Create segments of 1 second Time Series in the same fashion as with the `create_segments` algorithm
  - For _signal_ segments, the signal has to be fully contained in the segment: M_TOT € [33 ; 50] (solar masses) + SNR € [8 ; 20]
  - Convolutional Neural Network trained on this data: try to reach a FAR of 10^-6 (more important than the recall/efficiency rate)
    - Types of CNN used for now
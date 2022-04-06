**Objectives and status of the current working group:**

- Goal: create a classifier with 3 classes `signal` `noise` `glitch` to classify data within these classes

- The method used: 
  - Create segments of 1 second Time Series in the same fashion as with the `create_segments` algorithm
  - For _signal_ segments, the signal has to be fully contained in the segment: M_TOT € [33 ; 50] (solar masses) + SNR € [8 ; 20]
  - Convolutional Neural Network trained on this data to reach a FAR of 10^-6 (more important than the recall/efficiency rate)
  - Types of CNN used for now:
    - Classic CNN, with diff optimizer (Adam then NAdam), with additionnal filters: FAR >> 10^-6;
    - Then **Temporal Convolutional Network** (TCN), that work better. Problem: Receptive field != size of data. Solution: downsample data --> 1kHz;
    - Then **Inception Time Network** (IT), that also works well. Problem: Overfit appears very quickly, that nothing seem to solve.

**Anirudh's Study**

- By the mean of _Global Objectives_, use different _loss functions_ to use in these CNN. The objective being of minimizing the **False Alarm Rate**, which corresponds to the **False Positive Rate** (FPR). 
- First, identify the best _loss function_. Try with the original classic CNN, then with the other 2 (TCN & IT).

**Work to do**

- Summarize the work of Anirudh
- Implement the _loss functions_ selected into the Framework
- Try to solve the overfit problem of the **IT Network**.

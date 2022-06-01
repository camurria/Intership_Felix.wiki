#### Check how do <keras.metrics> work, why the metrics computed on the validation set doesn't work.
_Answered: tf.keras.metrics has a bug, the validation metrics work when calling keras.metrics_
#### The target study shows that there is no clear dependency on the target, we could choose a local minima as a working point.
#### Edoardo proposed to use the LAL tool [XLALSimBurstSineGaussian()](https://lscsoft.docs.ligo.org/lalsuite/lalsimulation/group___l_a_l_sim_burst__h.html#ga48af8749514bff7f73ff72dfad37d26f). This could be used to create fake and standardized glitch samples.
- Use also the Paper [Razzano 2018] to plot a Sine-Gaussian waveform, and tune it to have it of the same order of magnitude as the signals
- Check what happens in a more general way. For eg, use it only on testing to see how they are classified.

#### Check how real signals are classified. Be careful to treat the data in the same way : whiten(generate_signals/my_whiten) + bandpass
#### Softmax effect during the training
### Questions & Answers

- Fixing the randomness to have reproducible results:
It looks okay, I can continue by using a fixed seeded script. Eventually to have good results, I need to unfix it.
As for nested scripts, we have to check if fixing the seed on one "mother script" is enough for having it fixed on "daughter scripts".

- Classifier with two labels only:
The training "glitches+noises vs signals" do not work for me, but it was done previously by Agata successfully. Check sample-generator/1d-cnn-new/cnn-only...ipynb

- Batch size issues:
The solution given on Internet uses <reshape> that flattens inputs of the loss to one column only. It could be problematic but it seems to train correctly nonetheless.

- Changing the Framework:
A commit has been done, nothing seems to be problematic yet. Options have been deactivated (class weights, callbacks) but it is not useful on the first basis.

- Weights on different labels:
The weights seems to improve a bit, but it is not obvious. We do not understand completely what these "label weights" mean and how they are use in the scripts. Maybe it is just to reinforce a class that has less statistics, but maybe it is to emphasize a class as we would like.

### How to proceed next

- Make sure what is used is correctly understood, like the batch size, the label weights, etc.
- Draw conclusions of the different tests, to choose a direction, so that we can go on with the rest. For example, try with TCN or IT.'
- Conclusions should appear in a file summary, in order to use it for the internship report and to leave a trace of the work.
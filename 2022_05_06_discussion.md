## Presentation of the work of the last two months

### Jobs ran on Cineca:
  - The budget hours are computed in a weird way. The 600+ hours consumed by now are not representative of the jobs that were really ran.
    - **Action:** Understand the way the budget hours are computed
    - **Action:** Add the "send a mail" option on the batch jobs


### Presenting the work to GW experts: The jargon used by experts is specific to every field, to be understood, I need to be careful of some expressions:
  - The _False Alarm Rate_ is something connotated, it is better to use _False Positive Rate_.
  - The concepts of _Accuracy_, _Precision_ and _Recall_ should be reminded in the beginning.
  - A quick note on the tools used to make the classifier: explain how the samples are made (1 second, interval of masses, etc.)


### Reproductibility of the results: 
The trainings have a great part of randomness: when splitting the samples in train/test sets, when initializing, when applying _dropout_. It makes the results unreproductible.
  - **Action:** Estimate the error band associated to the trainings, or take the _average_ of 10 trainings instead of only one.


### Implementing the Global Objectives in the Framework:
  - It is the best and easiest way to work, because the Framework already has everything (weight classes, complex nets like IT or TCN, big dataset, etc.)
  - Two ways to go: work with TF 1.x (and "downgrade the Framework") or with TF 2.x (and "upgrade the Global Objectives")
    - Both ways end up with errors for now: work in progress
  - **Action:** Try if with the environment _gwcnn_ of Anirudh we get the same error as whith _tensorflow v1_


### How does the Global Objectives losses really work?
  - We need to make sure that the target asked does indeed work on a classifier with 3 classes.
    - **Action:** Understand how it is done. Can we emphasize on the **signal** class?
    - **Action:** Try a training with only two classes: _signal_ versus _noise_. 
    - **Action:** Is the class "1" the one studied? Try switching labels.
  


### Some improvements that can be made:
  - Like in the **Framework**, we could implement a _EarlyStopping_ method to get the model of the best epoch and not the last epoch.
  - When comparing different losses, make a unique graph with all the ROC curves, to compare them easily
  - The _weight class_ tool can be used to make up for the smaller number of **glitch** samples. It was noticed previously that this reweighing does not make much difference.
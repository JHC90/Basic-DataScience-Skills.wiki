# Keras Callbacks

Sowohl early stopping

A callback is a set of functions to be applied at given stages of the training procedure. You can use callbacks to get a view on internal states and statistics of the model during training.



[link1-Medium](https://medium.com/iitg-ai/how-to-use-callbacks-in-keras-to-visualize-monitor-and-improve-your-deep-learning-model-c9ca37901b28)

[link2-Machine-Learning-Mastery](https://machinelearningmastery.com/how-to-stop-training-deep-neural-networks-at-the-right-time-using-early-stopping/)


[Klasse Erklärung](https://theailearner.com/2019/07/15/keras-callbacks-earlystopping/)



## Bsp Early Stopping:


![](imgs/2020-05-09-16-08-46.png)

wichtig ist dass die Stopping-Condition gleich geschrieben ist. Bsp hätte der code acuh mit "....monitor="val_acc" anstelle von "....monitor = "val_accuracy" kompliert. nur wäre er dann ohne die Bedingung zu beachten blind durchgelaufen.
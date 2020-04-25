# Variablen & Platzhalter

## Variablen
* TensorFlow verfeinert die Parameter des Modells während der Optimierungsphase des Prozesses
* Variablen können während der gesamten Sitzung die Werte von Gewichten (weigths) und Neigungen (biases) erhalten.
* Variablen müssen initialisiert werden

## Platzhalter
* Platzhalter sind zu Beginn leer und werden dann dazu verwendet mit konkreten Trainingsdaten befüllt zu werden
* Platzhalter benötigen jedoch einen erwarteten, deklarierten Datentypen (tf.float32) mit einem optionalen „shape“ Argument.

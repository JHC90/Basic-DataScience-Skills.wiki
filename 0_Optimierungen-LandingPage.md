# Optimierungs-Strategien

Performance of machine learning algorithms depends critically on identifying a good set of hyperparameters. 
Mit der Optimierung versuchen wir eine Optimale Einstellung der HyperParamter zu erzielen. Optimierung ist in diesem Kontext nicht die Lossfunktion, sondern die Art und Weise wie wir "Epochen-übergreifend" mit den Hyperparamtern umgehen. Die Lossfunktion versucht innerhalb einer Epoche die besten Paramter zu erzielen

bsp Mögliche Hyperparamter im Kontext NN:
- Aktivierungs-Funktion
- Anzahl Hidden Layer
- Anzahl Neuronen im Layer
- Learning Rate
- Momentum
- 

Optimierung befasst sich damit immer den Besten Wert (normalerweise so hoch oder niedrig wie möglich) zu finden.

Mögliche Optimierungs-Implementierungen:<br>

    1. **Baysian**
    Probabilistische Optimierung, welche die Hyperparamter in Abhängigkeit zur Objective-Funktion errechnet. Baysian trackt die Performance der Modelle die es bisher errechnet hat und verbessert gezielt unter Berücksichtigung dessen welche Perofrmance mti welcher Hyperparamterkonfiguration bisher erzielt wurde.<br>
    Birgt die Gefahr in einem lokalen-Optimum hängen zu bleiben.

    2. **Random-Search**
    Wie es der Algorithmus bereits sagt werden hierbei willkürlich die Paramter verbessert

    3. **Hyperband**
    Erweiterung von Random Search angereichert um Early-Stopping


----
Implementierungen

1. [Keras-Tuner](https://github.com/JHC90/Basic-DataScience-Skills/blob/master/Literatur_Quellen/KerasTuning/Keras-Tuner.ipynb) // meine eigenes Tutorial zum Keras-Tuner
2. 
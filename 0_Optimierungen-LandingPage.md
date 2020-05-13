# Optimierungs-Strategien

Performance of machine learning algorithms depends critically on identifying a good set of hyperparameters. Mit die Optimierz

Optimierung befasst sich damit immer den Besten Wert (normalerweise so hoch oder niedrig wie möglich) zu finden.

Mögliche Optimierungs-Implementierungen:
    1. Baysian
    Probabilistische Optimierung, welche die Hyperparamter in Abhängigkeit zur Objective-Funktion errechnet. Baysian trackt die Performance der Modelle die es bisher errechnet hat und verbessert gezielt unter Berücksichtigung dessen welche Perofrmance mti welcher Hyperparamterkonfiguration bisher erzielt wurde.

    2. Random-Search
    Wie es der Algorithmus bereits sagt werden hierbei willkürlich die Paramter verbessert

    3. Hyperband
    Erweiterung von Random Search angereichert um Early-Stopping
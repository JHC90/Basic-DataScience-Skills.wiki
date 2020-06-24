# Supervised & Unsupervised Learning

![](imgs/2020-06-17-11-35-13.png)

# Supervised / überwachtes Lernen


![](imgs/2020-06-17-11-36-33.png)
wenn die Daten gelabelt = Beschriftet sind. Sprich man kann ein Modell aufsetzten und trainieren. Nachdem man die Predictions von dem erstellten Modell hat kann man diese gegen die Realität prüfen.
Trainiert ein Modell auf historischen gelabelten Daten. Sobald es trainiert ist kann es verwendet werden für ungelabelte Daten und damit kann man ein

Kann sowohl Regressions als auch Klassifikationsfragen sein.

Bei supervised Problemstellungen kann man in Train & Test splitten und die Qualität seines Modelle mit den [Evaluierungsmethoden](./0_Evaluationsmethoden.md) bewerten

# Unsupervised
wenn die Daten nicht gelabelt sind. Sprich man kann den Output des Modelles nicht gegen die Realität prüfen. (BSPW Cluster Analysis)

# Semi-Supervised
wenn die Daten nur zum Teil gelabelt sind. es gibt die Möglichkeit von den bekannten labels rückschlüsse auf die ungelabelten Daten zu schließen.(BSP Google-Drive Gesichtserkennung).

Der Algrithmus muss nach Mustern in den Daten suchen. Der Algorithmus sucht nach Subclustern => der Data-Scientist muss diese Cluster dann interpretieren

# Reinforcement
* Komponenten
  * Agent
  * Env
  * Actions
  * 

Der Algorithmus trainiert sich in der Simulation und kann diese bewerten.
Der Agent lernt den besten Umgang mit der Umwelt.

Instead of training data we need a score function that delivers a signal for success and failure 
- e.g. neural network learns to control a game avatar
- e.g. robot learns to grab a bag from a container full of bags. Experiments can only be executed in simulation, not in physical world. 
- e.g. robot learns to handle rubik's cube

---
Folien<br>
**Überblick:**


![](imgs/2020-04-23-10-40-02.png)

**Supvised:**
![](imgs/2020-04-23-10-40-15.png)
![](imgs/2020-04-23-10-42-43.png)

**unupvised:**
![](imgs/2020-04-23-10-44-02.png)
![](imgs/2020-04-23-10-44-37.png)

**Reinforement:**
![](imgs/2020-04-23-10-46-31.png)
![](imgs/2020-04-23-10-46-59.png)

# Algortihmen Überblick

Hier einige Überblicke wie man die richtigen Algorithmen Detektiert für den jeweiligen Anwenungsfall.

## Einteilung nach Supervised & Unsupervised & Reinforcement
![](imgs/2020-06-17-11-47-23.png)

![](imgs/2020-06-17-11-40-57.png)



**Supervised**
Daten sind gelabelt = Nach erstellung des Modells kann das Set gepürft werden
Die Daten liegen inform von "input|Output" vor.

**Unsupervised**
Kein label , Algorithmus soll muster finden, soll Cluster finden, Output steht noch nicht fest
Die Daten liegen inform von "input" da.

![](imgs/2020-10-06-08-35-28.png)

**Reinforcement**
Algorithmus lernt selbst, somit kommt der Algorithmus ohne die Existenz von Daten aus. Es braucht aber Eine Environement



------




## Einteilung nach tatsächlichem Algortihmus
![](imgs/2020-06-17-11-41-10.png)



![](imgs/2020-06-17-11-41-34.png)
https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html

![](imgs/2020-06-17-11-41-50.png)

![](imgs/2020-06-17-11-42-04.png)

![](imgs/2020-06-17-11-42-23.png)


### Regressions-Alg
Klassifizierung, output = kontinuierlich
Supervised Learning

bei Regression ist der Output kontinuierlich. Beispiel Bestimmung Wert einer Immobilie in Euro: Der Output kann unendlich viele Werte annehmen.

Basics:
![](imgs/2020-10-06-08-45-10.png)
im bild sehe ich dass eine x-Achse besteht = 1, dimensional
Steigung
Abstand, fehler
Regressions gerade
input, output

Algorithmen der Regression
- Linear Regression
- svr -> svm
- knn
- dt
- nn
- Svm


### Classification-Alg
Klassifizierung, output = Endlich = diskret 
Supervised Learning

![](imgs/2020-10-06-08-52-09.png)
in dem bild sehe ich dass 2 x achsen bestehen ? 2d, diy y Output ist in form und farbe gegegebn
Classification Algotihmen:
- CART
- Random Forest
- Bagging
- Boosting
- Classification
- KNN
- SVM
- Naive Bayes



### Clustering
Unsupervised Learning
Muster, Strukturen = > Cluster erkennen

### Neuronale Netze ~ Deep Learning
Können sowohl Regressionsaufgaben als auch Klassifikationsaufgaben lösen

Deep = es wird über mehrere Schichten, Layer gelernt


**Eval**
AUC
ROC
Accuracy
P&RE

### Regression vs Klassifikation
![](imgs/2020-10-06-08-38-11.png)




# Hierarchisches Cluseringbr>
<hr><hr>

## Ziel von hierarchischem Clustern
Im gegensatz <a href="https://www.naftaliharris.com/blog/visualizing-k-means-clustering/">K-Means</a> wissen wir nicht wieviele K es gibt. Durch das HC erhalten wir eine Baumstruktur = Dendogramm, das uns ermöglicht die Anzahl der Cluster zu determinieren. 

<hr><hr>

## Begriffe
* Dendogramm = Baumstruktur die bei der HC entsteht
* <a href="https://towardsdatascience.com/machine-learning-algorithms-part-12-hierarchical-agglomerative-clustering-example-in-python-1e18e0075019">Linkage-Criteria</a>
<img src="https://github.com/JHC90/Basic-DataScience-Skills/blob/master/Sample-Projects/Iris/imgs/ClusterDendogramm3.png?raw=true" alt="MDN">

<hr><hr>

## Ablauf HC:
der Algorithmus in dieser Erklärung läuft bottom up. = agglomerative Approach // top down wäre Divisive Approach
zwischen jedem möglichen Datenpaar wird ein Unähnlichkeitsmas erstellt (Euklid bzw Manhatten)<br>
Iteratives vorgehen<br>
jedes Datenpaar das am ähnlichsten ist wird zusammengeführt<br>
oberere Schritt wird solange wiederholt bis es nur noch ein Cluster gibt => Dendogramm abgeschlosen<br>
zwischen jedem möglichen Datenpaar wird ein Unähnlichkeitsmas erstellt (Euklid bzw Manhatten)<br>

<hr><hr>

## Auswahl Anzahl Cluster

 <a href="https://www.w3schools.com">




https://stackabuse.com/hierarchical-clustering-with-python-and-scikit-learn/
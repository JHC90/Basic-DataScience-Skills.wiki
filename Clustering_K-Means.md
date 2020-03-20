# K-Means:<br>
<hr><hr>

## Ziel von K-Means
unsupervised Modell. 
Versucht bei der Zuordnung der Punkte zu den Clustern die Distanz zum eigenen Zentroid zu minimieren & die Distanz zu den anderen Zentroiden zu maximieren. Unter dieser <a href="https://www.naftaliharris.com/blog/visualizing-k-means-clustering/">Webseite</a> ist eine sau gute interaktive veranschaulichung.

<hr><hr>

## Begriffe
* Iteration = wieoft fängt das modell von vorne an. von vorne heißt in diesem Fall dass die ersten Zentroide neu gesetzt werden und der Komplette run aller Datenpunkzuweisungen stattfindet

<hr><hr>

## Ablauf K-Means:
wir geben die Anzahl(k) der Cluster vor<br>
jeder Datenpunkt bekommt zufällig zahl zugewisen aus 1 bis k<br>
die ersten Zentroide werden clever gewählt<br>
ab jetzt läuft  der algorithmus iterativ bis sich die Zuweisung nicht mehr ändert(vgl while Änderunge fahre fort)<br>
für jedes Cluster wird ein Zentroid berechnet, dh bei 2 datenpunkten eben die häflte aus x & y = neues Zentroid, kommt nun eine dritter punkt hinzu so wird der zentroid aus 2 Datenpunkten verwendet. der nächste punkt via euklid oder Manhatten. "Der nächste Punkt" zu einem Zentroid wird somit durch die Ähnlichkeit determiniert<br>
mit jedem neuen Datenpunkt der zu einem Zentroid hinzukommt gibt es eine neue Position für das Zentroid<br>
jener Punkt der dem aktuell betrachteten Zentroid am nächsten liegt wird dem jeweiligen Cluster hinzugefügt => sind alle zentroide bestimmt next round<br>

<hr><hr>

## Pros & Cons:
### Pros:

leicht verständlich<br>
schenll<br>
Skalierbar bei großen Datensätzen<br>
erster Zentrodi wird smart gewählt<br>
<br>
### cons:
Anzahl K muss vorgegeben werden => Anzahl herausfinden ist eine Challenge<br>
kann nur lineare Grenzen feststellen // bei nicht linearen fragen ist K-Mean eine blöde Fragestellung<br>
!!! Outlier-Sensetive<br>
<hr><hr>


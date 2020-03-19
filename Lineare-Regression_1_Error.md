in der einfachen klassischen regression gilt die Formel:

<i>ˆf</i>(x) +  ɛ​ = Ŷ<br>

<i>f</i> =reale Funktion(kennt man nur dann wenn man dataset von hier ausgeneriert, das was man eigentlich sucht)<br>
<i>^f</i> = die geschätzte Funktion<br>
Ŷ = vorhergesagter wert<br>
Y = tatsächlicher Wert<br>
ɛ = Fehlerwert random besteht aus:<br>
* reducible Error<br>
verbessern duch tuning = besseres Modell, das hat im Grunde nichts mit dem konkreten ɛ zu tun, durch die neue auswahl eines modelles kann ich ein neues ɛ erhalten, das somit eben besser oder schlechter sein kann. Die Reduzierbaren Fehler entstehen durch Verzerrungen(Bias) und Varianz im Modell. DS versucht die beiden soweit wie möglich zu reduzieren. 

* irreducible Error<br>
Der Teil des Fehlers, der nicht vorhergesagt werden kann. das ist konkret ɛ. Wird normalerweise >0 sein. Liegt daran dass im Modell feature fehlen, die einfach nicht vorhanden sind. 


Ziel ist es grundsätzlich den reducible Error soweit als möglich zu verringern.

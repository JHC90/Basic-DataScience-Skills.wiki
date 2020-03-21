# Lagemaße
Wie es der Name bereits sagt, werden hier die Satischen Maße beschrieben.

<table style="width:100%">
    <tr>
        <th>Bezeichnung</th>
        <th>Synonyme</th>
        <th>Beschreibung</th>
        <th>Formel</th>
    </tr>
    <tr>
        <td>Mean</td>
        <td>average / Mittelwert / arithmetisches Mittel / Durchschnittswert</td>
        <td>The sum of all values divided by the number of values. Die Summe aller Werte durch die Anzahl der gesamten Werte liefert das arithmetische Mittel. Es zeigt auf „wo“ sich Daten befinden, nicht aber deren Verteilung.</td>
        <td><img src="https://raw.githubusercontent.com/JHC90/Basic-DataScience-Skills/master/Sample-Projects/ISLR/imgs/EDA_MEAN.PNG"></td>
    </tr>
    <tr>
        <td>Trimmed mean</td>
        <td></td>
        <td>The average of all values after dropping a fixed number of extreme values. Ist somit etwas robuster</td>
        <td><img src="https://raw.githubusercontent.com/JHC90/Basic-DataScience-Skills/master/Sample-Projects/ISLR/imgs/EDA_TrimmedMEAN.PNG"></td>
    </tr>
    <tr>
        <td>Weighted mean</td>
        <td>Weighted average</td>
        <td>The sum of all values times a weight divided by the sum of the weights</td>
        <td><img src="https://raw.githubusercontent.com/JHC90/Basic-DataScience-Skills/master/Sample-Projects/ISLR/imgs/EDA_WeightedMean.PNG"></td>
    </tr>
    <tr>
        <td>median</td>
        <td>50th percentile</td>
        <td>The value such that one-half of the data lies above and below. Der Median ist jener Wert der sich, wenn man eine Datenreihe auf- oder absteigend sortiert, in der Mitte der Datenpunkte befindet. Der Median ist im direkten Vergleich zu dem arithmetischen Mittel weniger Ausreißer  empfindlich.Der Median ist im Gegensatz zum arithmetischen Mittel weniger Ausreißer sensitiv. </td>
        <td></td>
    </tr>
    <tr>
        <td>Weighted median</td>
        <td>truncated mean</td>
        <td>The value such that one-half of the sum of the weights lies above and
below the sorted data</td>
        <td></td>
    </tr>
   <tr>
        <td>Harmonisches Mittel</td>
        <td></td>
        <td>Das harmonische Mittel ist eine Kennzahl, welche in Abhängigkeit von einer weiteren Einheit steht. (bspw. Geschwindigkeiten = Zeit / Strecke)</td>
        <td></td>
    </tr>
    <tr>
        <td>Modalwert</td>
        <td>Modus</td>
        <td>Der Modalwert ist der Wert, der in einer Datenreihe am häufigsten vorkommt. Er kann bei der Verteilung bzw. Zuordnung von Gewichten von Bedeutung sein. </td>
        <td></td>
    </tr>
    <tr>
        <td>Max.- Min Wert</td>
        <td></td>
        <td>Als das wohl einfachste Lagemaß sind größten und kleinsten Werte als Maximum und Minimum zu listen. Diese Werte sind Ausreißer-sensitiv.</td>
        <td></td>
    </tr>
    <tr>
        <td>Robust</td>
        <td>resistant</td>
        <td>Non sensetive to robust values</td>
        <td></td>
    </tr>
    <tr>
        <td>Quantil</td>
        <td>extreme Value</td>
        <td>Eine weitere Art Daten darzustellen ist mittels von Quantilen. Quantile sind die Aufteilung von aufsteigenden Datenserien in gleich große Blöcke. Für die Vereinfachung an dieser Stelle beschreiben wir lediglich Quartile; hierbei werden die Daten in 4 gleich große Blöcke aufgeteilt (vgl. Median = 2. Quartil). Jede Schnittfläche die hierbei entsteht nennt man Percentil.  
An dieser Stelle empfiehlt es sich nochmals die Beschreibung von Boxplots im Kapitel „Visualisierungen“ zu betrachten. 
Mit den Methoden der Quartile und der grafischen Veranschaulichung durch Boxplots lässt sich nun auch der Begriff Ausreißer beschreiben. Wenn wir den Begriff Interquartilsabstand (IQR) als die Spannweite zwischen dem ersten und dritten Quartil definieren, so sind Werte welche den Schwellwert von „Quartil 3 + 1,5 IQR“ überschreiten als Ausreißer zu betrachten.
</td>
        <td><img src="https://raw.githubusercontent.com/JHC90/Basic-DataScience-Skills/master/imgs/EDA_Quantile.png"></td>
    </tr>
    <tr>
        <td>Outlier</td>
        <td>extreme Value</td>
        <td>A data value that is very different from most of the data.</td>
        <td></td>
    </tr>
    <tr>
        <td>Neigung von Verteilungen</td>
        <td>
<table class="tg">
  <tr>
    <th class="tg-031e">Bedingung</th>
    <th class="tg-031e">Bezeichnung</th>
  </tr>
  <tr>
    <td class="tg-031e">Modus &gt; Median &gt; arithmetisches Mittel</td>
    <td class="tg-031e">Linksschief / Rechtssteil</td>
  </tr>
  <tr>
    <td class="tg-031e">Modus &lt; Median &lt; arithmetisches Mittel</td>
    <td class="tg-031e">Rechtsschief /Linkssteil</td>
  </tr>
  <tr>
    <td class="tg-031e">Median ~ arithmetisches Mittel</td>
    <td class="tg-031e">Symmetrisch</td>
  </tr>
</table>
</td>
        <td>Mit der Erkenntnis des arithmetischen Mittels und des Modalwerts lässt sich die Neigung einer Kurve bestimmen – die sogenannte Schiefe. Dazu werden die Daten von dem arithmetischen Mittel und dem Median einer Datenreihe benötigt. </td>
        <td><img src="https://raw.githubusercontent.com/JHC90/Basic-DataScience-Skills/master/imgs/NeigungVerteilung.jpg"></td>
    </tr>
</table>
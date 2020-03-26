# Quantile | Quartil | Perzentil



## Englisch 
quantile, percentile

## Erklärung
Eine weitere Art Daten darzustellen ist mittels von Quantilen. Quantile sind die Aufteilung von aufsteigenden Datenserien in gleich große Blöcke. Für die Vereinfachung an dieser Stelle beschreiben wir lediglich Quartile; hierbei werden die Daten in 4 gleich große Blöcke aufgeteilt (vgl. Median = 2. Quartil). Jede Schnittfläche die hierbei entsteht nennt man Percentil. An dieser Stelle empfiehlt es sich nochmals die Beschreibung von Boxplots im Kapitel „Visualisierungen“ zu betrachten. Mit den Methoden der Quartile und der grafischen Veranschaulichung durch Boxplots lässt sich nun auch der Begriff Ausreißer beschreiben. Wenn wir den Begriff Interquartilsabstand (IQR) als die Spannweite zwischen dem ersten und dritten Quartil definieren, so sind Werte welche den Schwellwert von „Quartil 3 + 1,5 IQR“ überschreiten als Ausreißer zu betrachten.
<tr>
</table>

## Begriffe
* Quantile sind Lagemaße einer Verteilung. Ein p-Quantil gibt an, bei welchem Wert einer Verteilung p % der Werte unterhalb dieses Wertes liegen.
* Quartile (lat. "Viertelwerte") sind die Quantile bei 25%, 50% und 75%. Das Quartil bei 25% wird auch als Q1 ("unteres Quartil"), das bei 50% als Q2 ("mittleres Quartil" = "Median") und das bei 75% als Q3 ("oberes Quartil") bezeichnet. Sie sind die in der Statistik mit am häufigsten verwendete Form der Quantile.
* Perzentile (lat. "Hundertstelwerte") teilen eine Verteilung in 100 gleich große Teile, also in 1-%-Teile auf und sind damit Prozentangaben. Perzentile teilen die Verteilung also in 1-%-Segmente – so entspricht z.B. das  Perzentil P40 dem Punkt in der Verteilung, unterhalb dessen 40% aller Werte einer Verteilung liegen.
ein Perzentil sagt aus, "welcher Prozentsatz unter diesen Wert fällt"(Das bedeutet, dass ein Perzentil-Wert von 95 Prozent angibt, dass 95 Prozent aller anderen Datenpunkte unter diesen Wert fallen) wichtig bei [Normalverteilung](./Statistics_Basics_015_Normalverteilung.md).



## Darstellung von Quartilen im Boxplot
<img src="./imgs/EDA_Quantile.PNG" alt="" />

# Verwendung
Hilft die Datenverteilung zu verstehen.
Außerdem können hier mittel IQR vorgehen Ausreißer dingfest gemacht werden. 
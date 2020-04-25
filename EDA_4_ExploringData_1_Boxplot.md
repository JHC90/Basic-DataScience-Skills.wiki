# Boxplot
kann als Indikator für die Imputation gewähltwerden. (bspw Titanic-Dataset: Impute das durchscnittliche Aler der Jeweiligen Klasse). Hierzu wird dann nochmals eine eigene Funktione geschrieben um den Klassendurchschnitt zu berechnen.
[BspImplementierungTitanic](https://github.com/JHC90/Basic-DataScience-Skills/blob/master/Model_Classification_Logistic_Regresseion.ipynb)




## Variablen
* Numerische 

## Erklärung
A plot introduced by Tukey as a quick way to visualize he distribution of data.
Somit kann auch die [Streuung](EDA_2_Streuungsmaße_SingleFeature_Dispersion.md) dargestellt werden.
Anders ausgedrückt die Percentile können dargestellt werden. Die Percentile messen die Verteilung der Daten

 Ein Ansatz Ausreißer herauszufiltern ist:
 alle Werte die "Percentil(3)+ 1,5 IQR < Ausreißer "

 einBoxplot wendet man logischerweise auf numerische Daten an. 

 # Begriffe
 * Fences = Whiskers


# Darstellung
hier gut der Median = 50% percentil dargestellt
## 1. Darstellung
<img src="./imgs/EDA_Boxplot.PNG" alt="MedianOdd">


## 2. Darstellung
<img src="./imgs/EDA_Quantile.PNG" alt="MedianOdd">




## Erweiterung
Plottet man nun im nächsten Schritt die [Density](./EDA_4_ExploringData_3_DensityEstimates.md) auf die y-Achse einesBoxplots, so erhält man die [Violing-Plots]()

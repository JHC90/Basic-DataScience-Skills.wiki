<h1>Logisitische Regression</h1>

Defintion

##  Exponential
y = 2^x
 Wächst sehr schnell sehr stark = die am "stärksten" wachsende Funktion


## "logistisch"
Logarithmus = 
Spiegeln der Exponential funktion, umklappen = Umkehrfunktion der exponential funktion
wächst mit zunahme von x weiter aber nich soweit wie die Expontiall, im Negativen y fält duese recht schnell

Schmiegen sich einem Wert an


# Darstellung von Logarithmus und Expnential
blau = logarihtmus funktion, hier ist der logarithmus zur basis 2 dargesteltl. Hätte man den natärütlichen Logarithmus, so würde man die Basis e verwenden
rot = exponential Funktion
![](imgs/2020-10-06-09-30-32.png)



# Logistische Transformation
![](imgs/2020-10-06-09-34-27.png)

P = wahrscheinlichkeit = Bereich zwischen 0&1
über dieses "anschmiegen" kann man gut probleme beschreiebn wo es 2 zustände gibt. 

BSP Krankheit
wir suchen ein modell ob patient krank ist oder nicht = binäres Problem. Gemssen an der oberen darstellung = hiermit können digitale 

# logistische Regression

![](imgs/2020-10-06-09-38-22.png)

von der **odd ratio** den logarithmus 

Ziel der logistischen Regression ist ausgehend von 
- **odd ratio** = (wahrscheinlichkeit durch gegenwarhschienlichkeit)
  hin zu 
- **logit** = Logarithmus von **odd ratio**
- **Logarithmische Regression** = Darstellung des Logits (mit Basis e = natürliche Logarihtmus) durch ein lineares modell darstellen.Das ist das Entscheidnene der logistischen Regression
  
bsp Krankheit
0 = Gesund
1 = krank


![](imgs/2020-10-06-09-51-00.png)

## Vergleich lineare und logistische Regression

![](imgs/2020-10-06-09-52-22.png)

Die logistische Regressison setzt den Bereit auf einen wert zwischen un 0 & 1

## multinominale Logistische Regression:
erweiterung um mehrere Outputs
merhere inputs 
mehrere outputs = bswp mehrere Y = lgit**s**










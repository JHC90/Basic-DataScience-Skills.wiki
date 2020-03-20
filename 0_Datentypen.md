
Wichtig für
* welche Visualisierung
* welches Modell
* welche Vorverarbeitung

# Aufteilung nach Quantitativ & Qualitativ
## Quantitative / Numeric / Continius
=> häufig Regression (! Vorsich! logistic Regression bspw für Klassifikation )
nehmen numerischen Wert entgegen (dtype in Python = int64, float64)<br>
bsp: was ist der Aktienkurs



## Qualitative / Categorical 
=> häufig Klassifikation
nehmen kategorischen Wert an
muss für die ML-Modelle entweder OHE oder Dummy Encoding durchlaufen.
bsp: welches Auto hat die besten werte

<hr><hr>

# key-Terms for Data-Types

<table style="width:100%">
    <tr>
        <th>Bezeichnung</th>
        <th>Synonyme</th>
        <th>Beschreibung</th>
        <th>Beispiel</th>
    </tr>
    <tr>
        <td>Continious</td>
        <td>interval, float, numeric</td>
        <td>Data that can take on any value in an interval.</td>
        <td>Thermometer</td>
    </tr>
    <tr>
        <td>Discrete</td>
        <td>integer, count, ratio</td>
        <td>Data that can take on only integer values, such as counts. Es gibt einen 0-Punkt</td>
        <td>Alter, gewicht, gehalt</td>
    </tr>
    <tr>
        <td>Categorical</td>
        <td>enums, enumerated, factors, nominal, polychotomous</td>
        <td>Data that can take on only a specific set of values representing a set of possible categories. Diese Daten können nicht sortiert werden(! vgl in dem Fall Ordinal)</td>
        <td>Animal Classification(Hund, Katze, Rind), politische Partei(CSU,FDP,Grün)</td>
    </tr>
    <tr>
        <td>Ordinal</td>
        <td>ordered factor</td>
        <td>Categorical data that has an explicit ordering. Hat aber keine Skalierung.</td>
        <td>beispiel in einem Fragebogen: selten, manchmal, oft</td>
    </tr>

    <tr>
        <td>Binary</td>
        <td>dichotomous, logical, indicator, boolean</td>
        <td>A special case of categorical data with just two categories of values (0/1, true/false).</td>
        <td>Frage Männlich / Weiblich</td>
    </tr>  
</table>
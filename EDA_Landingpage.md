# EDA-Landingpage

klassisches Vorgehen bei der EDA. Der großteil der Funktionen wird in meinem [Pandas-Erklärungen](https://github.com/JHC90/PrivatePythonCheats/blob/master/Packete/Packet_Visualisierung_Pandas.ipynb) gelistet


* df = pd.read_csv("./df.csv")
* print(type(df)) <br>
  ggf numpy => umwandeln
* df.shape
* df.isna()
* df.isna().any()
* df.isna().any().any()
* df.columns
* df.head()<br> 
  => check dass in der ersten Zeile keine unerwarteten werte vokrommen => Fragestellung (column names)
* df.tail()<br>
  => check dass in der letzten Zeile keine unerwarteten werte vokrommen
* df.info()
* df.describe()
* [Pairplott](./EDA_4_ExploringData_9_Pairplots.md)
* [Frequency-Table / Distribution Plot](./EDA_4_ExploringData_2_FrequencyTableHistogram.md)
* [Correaltion & Heatmap](EDA_4_ExploringData_4_Correlation.md)
* [Boxplot]()
* [FrequencyTable_Histogramm]()
* [Density_plot]()
* [Correlation]()
* [Scatte]()
* [Hexagonal-Binning]()
* [Contour-Plot]()
* [Violin-Plot]()
* 
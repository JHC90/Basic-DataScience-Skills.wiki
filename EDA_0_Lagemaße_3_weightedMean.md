# weighted mean
<table style="width: 100%;">
<tbody>
<tr>
<th>Englisch</th>
<th>Deutsch</th>
<th>Beschreibung</th>

</tr>
<tr>
<td>Weighted mean/average</td>
<td>gewichtetes Mittel</td>
<td>The sum of all values times a weight divided by the sum of the weights</td>
<tr>
</table>

# Formel
<img src="https://raw.githubusercontent.com/JHC90/Basic-DataScience-Skills/master/Sample-Projects/ISLR/imgs/EDA_WeightedMean.PNG" alt="" />

# Verwendung
bspw bei einem einkauf: hier kauf man zu einem Preis p eine Anzahl n eines produktes
(je nach Ansicht) ist nun P die gewichtung(ode in anderem Szenraio eben die Anzahl), je nachdem was man genau betrachtet.

## Anwedungsbsp.
### Expected Value = kind of the Weighted Mean
A special type of categorical data is data in which the categories represent or can be mapped to discrete values on the same scale. A marketer for a new cloud technology, for example, offers two levels of service, one priced at \$300/month and another at \$50/month. The marketer offers free webinars to generate leads, and the firm figures that 5% of the attendees will sign up for the \$300 service, 15% for the \$50 service, and 80% will not sign up for anything. This data can be summed up, for financial purposes, in a single “expected value,” which is a form of weighted mean in which the weights are probabilities. The expected value is calculated as follows:

1. Multiply each outcome by its probability of occurring.
2. Sum these values.
   
In the cloud service example, the expected value of a webinar attendee is thus \$22.50 per month, calculated as follows:

$EV = (0.05)(300)+ (0.15)(50) + (0.8)(0)$

The expected value is really a form of weighted  mean: it adds the ideas of future expectations and probability weights, often based on subjective judgment.
Expected value is a fundamental concept in business valuation and capital budgeting—for example, the expected value of five years of profits from a new acquisition, or the expected cost savings from new patient management software at a clinic.
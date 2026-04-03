# Zeitreihenanalyse der globalen Lebenserwartung 1999–2023 nach Kontinenten

## Problem
Wie haben sich die durchschnittliche Lebenserwartung und die Länderstreuung in verschiedenen Kontinenten von 1999 bis 2023 entwickelt, und welche kurzfristigen Abweichungen lassen sich durch globale Ereignisse wie die COVID-19-Pandemie erklären?

## Datensatz
https://www.kaggle.com/datasets/bushraqurban/world-health-indicators-dataset?

## Vorgehensweise
1. **Datenbereinigung**  
    - Auswahl relevanter Spalten: Nur Country, Year und Life_expect werden behalten und neu benannt.
    - Umwandlung der Jahreswerte: Year wird in ein Datumsformat (datetime) konvertiert.
    - Zuordnung der Länder zu Kontinenten: Neue Spalte Continent mit Zuordnung über continent_map; unbekannte Länder werden als „Other“ gekennzeichnet.
    - Aggregation pro Jahr und Kontinent: Berechnung von Mittelwert (mean) und Standardabweichung (std) der Lebenserwartung.
    - Glättung der Daten: 5-Jahres-Rolling Mean für den Mittelwert, um Trends zu visualisieren.
    - Visualisierung der Streuung: ±1 Standardabweichung wird als schattierte Fläche angezeigt.

2. **Explorative Analyse (EDA)**  
    - South Amerika
    - North America (Canada)
    - Asien
    - Europa
    - Afrika

3. **Visualisierung**  
    - Zeitreihenanalysen, um Trends zu visualisieren 
 
## Ergebnisse
## Explorative Analyse: South Amerika
**Analyse:**
Südamerika – Lebenserwartung 1999–2023
**Langfristiger Trend (1999–2019)**
Die durchschnittliche Lebenserwartung in Südamerika zeigt einen kontinuierlichen Anstieg von ca. 71,5 Jahren auf knapp 76 Jahre. Dieser Aufwärtstrend ist relativ stabil, mit einer Standardabweichung von ±2 Jahren, was auf eine moderate Heterogenität zwischen den Ländern hinweist.
**Variabilität / Streuung**
Die Streuung von ±2 Jahren deutet darauf hin, dass die Länder in Südamerika eine gewisse Differenz in der Entwicklung der Lebenserwartung aufweisen, die aber nicht extrem groß ist – der Trend ist also über die meisten Länder hinweg konsistent.
**Abweichung ab 2019**
Ab 2019 ist ein Knick in der Kurve erkennbar: Die Lebenserwartung sinkt bis 2023 um etwa 1 Jahr. Diese Abweichung fällt klar mit der COVID-19-Pandemie zusammen, die einen kurzfristigen Rückgang der Lebenserwartung verursacht hat. Solche kurzfristigen Ereignisse können in Zeitreihenanalysen gut identifiziert werden und zeigen die Sensitivität des Systems auf externe Schocks.
**Interpretation**
Der langfristige Trend zeigt den Erfolg von Fortschritten im Gesundheitswesen, medizinischer Versorgung und sozioökonomischer Entwicklung. Die temporäre Abweichung durch COVID-19 illustriert, dass selbst kontinuierlich steigende Zeitreihen durch plötzliche Krisen unterbrochen werden können.

## Explorative Analyse: North-America(Canada)
**Analyse:**
Nordamerika – Lebenserwartung (Canada) 1999–2023
**Langfristiger Trend (1999–2019)**
Die Lebenserwartung in Canada zeigt einen stetigen Anstieg von 78,5 Jahren auf knapp unter 82 Jahre bis 2019. Da nur ein Land untersucht wird, gibt es keine Streuung, die Linie entspricht also exakt den gemessenen Werten.
**Abweichung / Plateau ab 2019**
Ab 2019 fällt die Lebenserwartung leicht auf 81,75 Jahre bis 2022, danach stabilisiert sie sich bis 2023. Dies erzeugt ein kurzes Plateau in der Zeitreihe. Der Rückgang und die anschließende Stabilisierung fallen in die Periode der COVID-19-Pandemie.
**Interpretation**
Das Plateau zeigt, dass Canada zwar kurzfristig von der Pandemie betroffen war, sich aber relativ schnell erholt hat. Die kontinuierliche langfristige Zunahme verdeutlicht, dass der Anstieg der Lebenserwartung über zwei Jahrzehnte robust war.
**Besonderheit**
Keine Streuung, da nur ein Land betrachtet wird.

## Explorative Analyse: Asien
**Analyse:** 
Asien – Lebenserwartung 1999–2023
**Langfristiger Trend (1999–2020)**
Die durchschnittliche Lebenserwartung in Asien steigt von 71 Jahren im Jahr 1999 auf 77,5 Jahre bis 2020. Der Trend ist relativ kontinuierlich, was auf allgemeine Fortschritte in Gesundheitssystemen, Ernährung und sozioökonomischer Entwicklung hinweist.
**Variabilität / Streuung**
Asien zeigt von Beginn an eine große Streuung zwischen -8 und +8 Jahren, bedingt durch die hohe Heterogenität der Länder (entwickelte Staaten vs. Entwicklungsländer). Bis 2019 verringert sich die Streuung leicht auf -7 bis +7, was auf eine gewisse Angleichung der Lebenserwartung innerhalb der Region hindeutet.
**Abweichung während der COVID-19-Pandemie (2020–2022)**
2021 vergrößert sich die Streuung wieder auf -8 bis +8, was die unterschiedliche Betroffenheit einzelner Länder zeigt.
Gleichzeitig sinkt die durchschnittliche Lebenserwartung leicht von 77,5 auf 77,4 Jahre bis 2023.
Der Rückgang ist moderater als in Amerika, da die Auswirkungen der Pandemie über die riesige Bevölkerung und die heterogenen Länder unterschiedlich stark verteilt sind.
**Interpretation**
Die Pandemie erzeugt kurzfristige Abweichungen, die durch die große Heterogenität der Region weniger sichtbar werden.
Die langfristige Aufwärtsentwicklung bleibt robust.
Die Streuung zeigt anschaulich, dass Fortschritte und Rückschläge nicht gleichmäßig verteilt sind

## Explorative Analyse: Europa
**Analyse:** 
Europa – Lebenserwartung 1999–2023
**Langfristiger Trend (1999–2019)**
Die durchschnittliche Lebenserwartung in Europa steigt von knapp 78,5 Jahren im Jahr 1999 auf 82,1 Jahre bis 2019. Der Anstieg ist kontinuierlich und gleichmäßig, was die stabile Entwicklung der Gesundheitssysteme und sozialen Bedingungen in europäischen Ländern widerspiegelt.
**Variabilität / Streuung**
Die Streuung ist sehr gering, zwischen etwa ±0,8 und ±1,1 Jahren, was auf eine homogene Entwicklung zwischen den europäischen Ländern hinweist.
2019 zeigt sich ein kurzfristiger Rückgang der Streuung auf etwa ±0,65 Jahre, danach weitet sie sich bis 2023 wieder auf ±1 aus.
**Abweichung während der COVID-19-Pandemie (2019–2023)**
Ein kurzes Plateau ist 2019–2020 erkennbar, gefolgt von einem leichten Rückgang der Lebenserwartung auf 82 Jahre bis 2023.
Die Pandemie verursacht somit einen sichtbaren, aber moderaten Effekt, deutlich geringer als in Amerika, was die Robustheit der europäischen Gesundheitssysteme widerspiegelt.
**Interpretation**
Europa zeigt eine stabile, homogene Entwicklung, mit nur minimalen Schwankungen zwischen den Ländern.
COVID-19 wirkt sich nur kurzfristig aus, und die geringe Streuung zeigt, dass die Abweichungen zwischen den Ländern sehr klein sind.
Die kontinuierliche Aufwärtsbewegung verdeutlicht die langfristige Robustheit der Lebenserwartung in der Region.

## Explorative Analyse: Afrika
**Analyse:** 
Afrika – Lebenserwartung 1999–2023
**Langfristiger Trend (1999–2019)**
Die durchschnittliche Lebenserwartung beginnt 1999 bei etwa 53 Jahren und sinkt bis 2004 auf 52 Jahre.
Ab 2004 steigt sie kontinuierlich bis 2019 auf 59 Jahre.
Ab 2019 fällt sie bis 2023 leicht auf 58 Jahre, was die COVID-19-Pandemie reflektiert.
**Variabilität / Streuung**
1999 beginnt die Streuung bei ±8 Jahren, sinkt bis 2005 auf ±3 Jahre und steigt dann bis 2019 auf ±10 Jahre.
Bis 2023 sinkt sie wieder auf ±6 Jahre.
Die hohe Streuung verdeutlicht die sehr heterogene Entwicklung zwischen afrikanischen Ländern, z. B. Länder mit hohen Gesundheitsinvestitionen vs. Länder mit Krisen oder schlechter medizinischer Infrastruktur.
**Abweichungen 2004–2006**
Die Zeitspanne 2004–2006 zeigt ein Plateau bei ±3 Jahren Streuung und einem leichten Anstieg der durchschnittlichen Lebenserwartung.
Historisch lässt sich dies nicht auf eine einzelne Pandemie oder Krise zurückführen, sondern eher auf regionale Unterschiede in Gesundheit, HIV/AIDS-Behandlung und Kindersterblichkeit.
Viele Länder in Afrika führten in dieser Zeit Anti-HIV/AIDS-Programme ein, insbesondere Zugang zu antiretroviralen Therapien wurde ausgeweitet (z. B. in Südafrika, Uganda, Botswana).
Gleichzeitig stabilisierte sich die Kindersterblichkeit in einigen Regionen nach der Millennium-Entwicklungsagenda von 2000.
Einige Länder litten aber noch unter Konflikten oder schlechter Infrastruktur, daher die Heterogenität.
**Interpretation**
Die durchschnittliche Lebenserwartung ist niedriger als auf allen anderen Kontinenten, was den Entwicklungsstand und die historischen Belastungen reflektiert.
Die große Streuung zeigt die starken Unterschiede zwischen den Ländern.
Der Rückgang ab 2019/2020 markiert COVID-19, der aber im Vergleich zu Amerika weniger drastisch wirkt, wahrscheinlich aufgrund der unterschiedlichen Altersstruktur (junge Bevölkerung) und der bereits bestehenden Herausforderungen im Gesundheitswesen.

## Fazit
Die Zeitreihenanalyse der Lebenserwartung über die letzten zwei Jahrzehnte zeigt einen klaren globalen Aufwärtstrend, der jedoch stark von der Region abhängt. Europa und Nordamerika weisen die höchsten Werte und eine geringe Streuung auf, was stabile, homogene Gesundheitssysteme und sozioökonomische Bedingungen reflektiert. Südamerika und Asien zeigen moderate bis große Streuungen, die auf unterschiedliche Entwicklungsstände und nationale Bedingungen hinweisen. Afrika hat sowohl die niedrigste durchschnittliche Lebenserwartung als auch die größte Heterogenität zwischen den Ländern.

Kurzfristige Abweichungen, insbesondere Rückgänge oder Plateaus ab 2019, lassen sich klar auf die COVID-19-Pandemie zurückführen. Die Auswirkungen variieren jedoch: In Nord- und Südamerika sind sie am deutlichsten, in Europa moderat, in Asien und Afrika weniger stark ausgeprägt.

Insgesamt verdeutlicht die Analyse, dass langfristige Fortschritte in der Lebenserwartung robust sind, kurzfristige externe Schocks jedoch messbare Effekte erzeugen. Die Kombination aus Mittelwerten und Streuung erlaubt zudem, Ungleichheiten zwischen Ländern und Regionen zu quantifizieren und die Resilienz gegenüber globalen Krisen zu erkennen.
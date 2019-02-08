# Korpusdateien

Das Korpus setzt sich aus mehreren Samples zusammen, wobei jedes Sample einen zufällig gezogenen Ausschnitt aus einem Text darstellt.

Die Dateinamen sind folgendermaßen aufgebaut:
`textquelle_textid_samplenummer`

Beispiel: `digbib_123_2` bedeutet: Dies ist der zweite gezogenen Ausschnitt aus dem Text mit der (projektinternen) ID 123, der aus Textquelle digbib stammt.
 
# Metadatentabelle
| Metadatum | Werte                                                                                                     | Beschreibung                                                                                                                                                      |
|-----------|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| year      | Zahl zwischen 1840 und 1919                                                                               | Erscheinungsjahr des Textes (bei digBib-Texten: Ersterscheinungsjahr, falls verfügbar)                                                                            |
| decade    | Zahl in 10er Schritten                                                                                    | Erscheinungsdekade des Textes                                                                                                                                     |
| source    | digBib, grenz, mkhz                                                                                       | Textquelle; bei mkhz wird noch ein Kürzel für die jeweilige Zeitung/Zeitschrift beigefügt                                                                         |
| title     | String, undefined                                                                                         | Titel des Textes, falls bekannt                                                                                                                                   |
| author    | String, undefined                                                                                         | Autor des Textes, falls bekannt                                                                                                                                   |
| fictional | yes, no                                                                                                   | Ist der Textausschnitt fiktional?                                                                                                                                 |
| text_type | Erzähltext, Kommentar, Anzeige, Reportage, Nachrichten, Biographie, Rezension, Reisebericht/Brief, unsure | Texttyp; wenn ein Ausschnitt mehrere Texttypen enthält (z.B. Kommentar und Anzeigen), wird nach dem dominanten Typ klassifiziert oder ansonsten ‚unsure’ vergeben |

## Auflösung der Zeitungssiglen der Textquelle mkhz

XXX
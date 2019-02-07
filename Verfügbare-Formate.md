# XML-Format (TEI-kompatibel)

Unterordner: xml

# Spaltenbasiertes Textformat

Unterordner: txt

Die Korpus-Metadaten sind verfügbar in der Datei metadata_beta-release.xlsx

Das Korpus setzt sich zusammen aus einzelnen UTF-8 kodierten Dateien mit der Endung "tsv" (tab-separated values). Jede davon enthält den Text eines Samples in Spaltendarstellung, wobei die Spalten mit Tabstopps getrennt sind und jede Zeile einem Token entspricht (Tokenisierung wurde durchgeführt mit dem [CAB-Dienst](https://kaskade.dwds.de/demo/cab/file) des [Deutschen Textarchivs](http://www.deutschestextarchiv.de)).

## Spaltenübersicht

Neben den Annotationen des Redewiedergabe-Projekts werden auch automatisch erstellte morpho-syntaktische Informationen zur Verfügung gestellt. 

| Spalte    | Beschreibung                                                                                        |
|-----------|-----------------------------------------------------------------------------------------------------|
| tok       | Token (erstellt mit DTA-CAB)                                                                        |
| normtok   | Token in normalisierter Schreibung (erstellt mit DTA-CAB)                                           |
| lemma     | Lemma (erstellt mit DTA-CAB)                                                                        |
| pos       | morphologische Information (erstellt mit DTA-CAB)                                                   |
| rfpos     | morphologische Information (erstellt mit dem RF-Tagger)                                             |
| sentstart | Information, ob das Token am Satzanfang steht; Werte: yes/no (Satzendeerkennung beruht auf DTA-CAB) |
| stwr      | Redewiedergabe-Annotation (Form siehe unten)                                                        |
| frame     | Redeeinleitungsphrase                                                                               |
| speaker   | Sprecher                                                                                            |
| intexpr   | Redeeinleitungswort/-wörter                                                                         |

Die verwendeten NLP-Werkzeuge sind:
* Tokenisierung,  



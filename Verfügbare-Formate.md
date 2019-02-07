# XML-Format (TEI-kompatibel)

Unterordner: xml

# Spaltenbasiertes Textformat

Unterordner: txt

Die Korpus-Metadaten sind verfügbar in der Datei metadata_beta-release.xlsx

Das Korpus setzt sich zusammen aus einzelnen UTF-8 kodierten Dateien mit der Endung "tsv" (tab-separated values). Jede davon enthält den Text eines Samples in Spaltendarstellung, wobei die Spalten mit Tabstopps getrennt sind und jede Zeile einem Token entspricht (Tokenisierung wurde durchgeführt mit dem [CAB-Dienst](https://kaskade.dwds.de/demo/cab/file) des [Deutschen Textarchivs](http://www.deutschestextarchiv.de)).

## Spaltenübersicht

Neben den Annotationen des Redewiedergabe-Projekts werden auch automatisch erstellte morpho-syntaktische Informationen zur Verfügung gestellt. 

| Spalte    | Beschreibung                                                                                        | Typ                       |
|-----------|-----------------------------------------------------------------------------------------------------|---------------------------|
| tok       | Token (Tokenisierung mit CAB)                                                                        | Oberfläche                |
| normtok   | Token in normalisierter Schreibung (erstellt mit CAB)                                           | NLP-Information           |
| lemma     | Lemma (erstellt mit DTA-CAB)                                                                        | NLP-Information           |
| pos       | morphologische Information (erstellt mit CAB)                                                   | NLP-Information           |
| rfpos     | morphologische Information (erstellt mit dem RF-Tagger)                                             | NLP-Information           |
| sentstart | Information, ob das Token am Satzanfang steht; Werte: yes/no (Satzendeerkennung beruht auf CAB) | NLP-Information           |
| stwr      | Redewiedergabe-Annotation (Form siehe unten)                                                        | Redewiedergabe-Annotation |
| frame     | Redeeinleitungsphrase                                                                               | Redewiedergabe-Annotation |
| speaker   | Sprecher                                                                                            | Redewiedergabe-Annotation |
| intexpr   | Redeeinleitungswort/-wörter                                                                         | Redewiedergabe-Annotation |

Referenzen für die verwendeten NLP-Werkzeuge
CAB ("Cascaded Analysis Broker" for error-tolerant linguistic analysis): Jurish, B. Finite-state Canonicalization Techniques for Historical German. PhD thesis, Universität Potsdam, 2012 (defended 2011). URN urn:nbn:de:kobv:517-opus-55789. [Dokumentation](http://odo.dwds.de/~moocow/software/DTA-CAB)    



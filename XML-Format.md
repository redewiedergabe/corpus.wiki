# Allgemeine Angaben

Unterordner: xml

Das Korpus setzt sich aus TEI-validen XML-Dateien zusammen. Jede davon enthält den Text eines Samples und die Annotationen des Redewiedergabeprojekts. 
Ein Schema vom Typ RelaxNG XML Syntax wurde erstellt, in dem die TEI Module für Linguistic corpora an das Annotationsschema des Redewiedergabe-Projekts angepasst wurden. Im folgenden Abschnitt wird beschrieben, welche Elemente wie erweitert wurden. 

Schema: tei_rw_beta_corpus.rng

# TEI-Elemente
| Element | Element-Beschreibung | Attribut       | Attribut-Beschreibung                                              |
|---------|----------------------|----------------|--------------------------------------------------------------------|
| said    | RW-Annotation        | id             | eindeutige ID                                                      |
| said    | RW-Annotation        | mode           | Wiedergabetyp                                                      |
| said    | RW-Annotation      | content        | Medium                                                             |
| said    | RW-Annotation      | level          | Grad der Einbettung in andere Wiedergaben                          |
| said    | RW-Annotation      | nonFact        | in der Textwelt nicht wirklich ausgeführte Rede, z.B. hypothetisch |
| said    | RW-Annotation      | prag           | pragmatisch anderer Zweck der Wiedergabe, z.B. Redewendungen       |
| said    | RW-Annotation      | metaph         | metaphorische Wiedergabe                                           |
| said    | RW-Annotation      | border         | Grenzfälle der Wiedergabe, z.B. Gefühle                            |
| seg     | -                    | id             | eindeutiger Identifikator                                          |
| seg     | -                    | type="frame"   | Redeeinleitungsphrase                                              |
| seg     | -                    | pos            | Position der Redeeinleitungsphrase relativ zur Wiedergabe          |
| seg     | -                    | type="speaker" | Sprecher                                                           |
| seg     | -                    | type="intExpr" | Redeeinleitungswort/-wörter                                        |
| note | -                    | | Fußnotentext                                        |


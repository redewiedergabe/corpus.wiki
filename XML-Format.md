# Allgemeine Angaben

Unterordner: xml

Das Korpus setzt sich aus TEI-validen XML-Dateien zusammen. Jede davon enthält den Text eines Samples und die Annotationen des Redewiedergabeprojekts. 
Ein Schema vom Typ RelaxNG XML Syntax wurde erstellt, in dem die TEI Module für Linguistic corpora an das Annotationsschema des Redewiedergabe-Projekts angepasst wurden. Im folgenden Abschnitt wird beschrieben, welche Elemente wie erweitert wurden. 

Schema: tei_rw_beta_corpus.rng

# TEI-Elemente
| Element | Element-Beschreibung                               | Attribut       | Attribut-Beschreibung                                              | Typ           |
|---------|----------------------------------------------------|----------------|--------------------------------------------------------------------|---------------|
| said    | Rede-, Gedanken- oder Schreibwiedergabe-Annotation | id             | eindeutige ID                                                      | RW-Annotation |
| said    | Rede-, Gedanken- oder Schreibwiedergabe-Annotation | mode           | Wiedergabetyp                                                      | RW-Annotation |
| said    | Rede-, Gedanken- oder Schreibwiedergabe-Annotation | content        | Medium                                                             | RW-Annotation |
| said    | Rede-, Gedanken- oder Schreibwiedergabe-Annotation | level          | Grad der Einbettung in andere Wiedergaben                          | RW-Annotation |
| said    | Rede-, Gedanken- oder Schreibwiedergabe-Annotation | nonFact        | in der Textwelt nicht wirklich ausgeführte Rede, z.B. hypothetisch | RW-Annotation |
| said    | Rede-, Gedanken- oder Schreibwiedergabe-Annotation | prag           | pragmatisch anderer Zweck der Wiedergabe, z.B. Redewendungen       | RW-Annotation |
| said    | Rede-, Gedanken- oder Schreibwiedergabe-Annotation | metaph         | metaphorische Wiedergabe                                           | RW-Annotation |
| said    | Rede-, Gedanken- oder Schreibwiedergabe-Annotation | border         | Grenzfälle der Wiedergabe, z.B. Gefühle                            | RW-Annotation |
| seg     | -                                                  | id             | eindeutiger Identifikator                                          | RW-Annotation |
| seg     | -                                                  | type="frame"   | Redeeinleitungsphrase                                              | RW-Annotation |
| seg     | -                                                  | pos            | Position der Redeeinleitungsphrase relativ zur Wiedergabe          | RW-Annotation |
| seg     | -                                                  | type="speaker" | Sprecher                                                           | RW-Annotation |
| seg     | -                                                  | type="intExpr" | Redeeinleitungswort/-wörter                                        | RW-Annotation |




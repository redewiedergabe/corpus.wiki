Dies ist ein Kurzüberblick über die im Redewiedergabe-Korpus verwendeten Annotationen, deren Struktur und Bezeichnungen. 

Um die Bedeutung und Anwendung dieser Kategorien wirklich zu verstehen, empfehlen wir unbedingt, die [detaillierten Annotationsrichtlinien](http://redewiedergabe.de/richtlinien/richtlinien.html) auf unserer Projekthomepage hinzuzuziehen.

Schreibung und Formatierung der Attribute weichen in den Ausgabeformaten [Spaltenbasiertes Textformat](https://github.com/redewiedergabe/corpus/wiki/Spaltenbasiertes-Textformat) und XML-Format leicht voneinander ab (siehe Dokumentation der Formate).

# Kategorie STWR (Speech, Thought, Writing Representation)
## Hauptattribute
Diese Attribute sind für jede STWR-Annotation ausgefüllt.

| Kategorie | Werte                                    | Mögliche kombinierte Werte                                                       |
|-----------|------------------------------------------|-------------------------------------------------------------------------|
| type      | direct, freeIndirect, indirect, reported | indirect_freeIndirect                                                   |
| medium    | speech, thought, writing                 | speech_thought, speech_writing, thought_writing, speech_thought_writing |
| id        | _Zahl_                                   |                                                                         |

Die ID bezieht bezieht sich auf IDs von frame, speaker und intExpr und kann auch getrennte STWR-Annotationen verknüpfen (z.B. durch frame getrennte direkte Wiedergaben). 

## Nebenattribute
Diese Attribute sind optional.

| Kategorie | Werte                                       |
|-----------|---------------------------------------------|
| level     | _Zahl_ (wenn fehlend, ist level=1 impliziert) |
| non-fact  | yes                                         |
| border    | state, percept, unspec, [feel]              |
| prag      | yes                                         |
| metaph    | yes                                         |

_Hinweis: Wert feel für border ist nicht mehr Teil der Annotationsrichtlinien, aber noch bei einigen älteren Annotationen vorhanden._ 

# Annotationen Frame, Speaker und Intexpr

Diese Annotationen tragen jeweils nur das obligatorische Attribut id (_Zahl_).

Die ID verknüpft die Annotationen mit einer oder mehreren STWR-Annotationen. speaker und intExpr können mehr als eine id enthalten, wenn sie sich auf mehreren unterschiedliche Annotationen beziehen.

# Strukturelle Hinweise
* STWR-Annotationen können ineinander verschachtelt sein. Im Beta-Release ist die maximale Verschachtelungstiefe level=5 (ein Vorkommen).
* Frame-Annotationen können in Ausnahmefällen ebenfalls ineinander verschachtelt sein (ein Vorkommen im Beta-Release).
* Intexpr-Annotationen umfassen meist nur ein Wort, können aber auch Phrasen umfassen. Für eine Frame-Annotation können mehrere Intexpr-Annotationen vorliegen. Dies sind dann entweder koordinierte Elemente oder Teile einer Phrase, die nicht zusammenstehen.
* Für eine Frame-Annotation können mehrere Speaker-Annotationen vorliegen. Dies sind dann koordinierte Elemente (mehrere Personen).

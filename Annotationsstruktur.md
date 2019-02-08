Dies ist ein Kurzüberblick über die im Redewiedergabe-Korpus verwendeten Annotationen, deren Struktur und Bezeichnungen. 

Um die Bedeutung und Anwendung dieser Kategorien wirklich zu verstehen, empfehlen wir unbedingt, die [detaillierten Annotationsrichtlinien](http://redewiedergabe.de/richtlinien/richtlinien.html) auf unserer Projekthomepage hinzuzuziehen.

Schreibung und Formatierung der Attribute weichen in den Ausgabeformaten [Spaltenbasiertes Textformat](https://github.com/redewiedergabe/corpus/wiki/Spaltenbasiertes-Textformat) und XML-Format leicht voneinander ab (siehe Dokumentation der Formate).

# Annotation STWR (Speech, Thought, Writing Representation)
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

Diese Annotationen tragen jeweils nur das obligatorische Attribut id (_Zahl_). Diese ID verknüpft die Annotationen miteinander und mit einer oder mehreren STWR-Annotationen. 

Speaker-Annotationen können mehr als eine ID enthalten, wenn sie sich auf mehrere unterschiedliche STWR-Annotationen beziehen.

Frame-Annotationen können nur STWR-Annotationen mit den Typen direct oder indirect zugeordnet sein. Intexpr-Annotationen können zusätzlich auch STWR-Annotationen mit dem Typ reported zugeordnet sein. Speaker-Annotationen können allen STWR-Typen zugeordnet sein.

Intexpr-Annotationen befinden sich immer innerhalb von Frame-Annotationen oder von STWR-Annotationen mit dem Typ reported.

Meist ist jeder Frame-Annotation eine Intexpr und eine Speaker-Annotation zugeordnet. Davon gibt es jedoch Abweichungen:
* Für eine Frame-Annotation können mehrere Intexpr-Annotationen vorliegen. Dies sind dann entweder koordinierte Elemente ("er _bat_ und _bettelte_") oder Teile einer Phrase/mehrteiligem Verb, die nicht zusammenstehen ("er _rief_ laut _aus_").
* Für eine Frame-Annotation können mehrere Speaker-Annotationen vorliegen. Dies sind dann koordinierte Elemente (mehrere Personen).
* Es kann Frame-Annotationen geben, denen weder Speaker noch Intexpr zugeordnet ist (wenn diese nicht identifizierbar waren)
 



# Weitere strukturelle Hinweise
* STWR-Annotationen können ineinander verschachtelt sein. Im Beta-Release ist die maximale Verschachtelungstiefe level=5 (ein Vorkommen).
* Frame-Annotationen können in Ausnahmefällen ebenfalls ineinander verschachtelt sein (ein Vorkommen im Beta-Release).


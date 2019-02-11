This is a short overview over the annotations used in the "Redewiedergabe" corpus, their structure and names.

To really understand the meaning and usage of these categories, we strongly recommend consulting the [detailed annotation guidelines](http://redewiedergabe.de/richtlinien/richtlinien.html) on our project homepage (in German).

Spelling and formatting of the attribute names differ slightly in the output formats [column-based text format](https://github.com/redewiedergabe/corpus/wiki/Column-based-text-format) and XML format (cf. documentation of these formats).

# Annotation STWR (Speech, Thought, Writing Representation)
## Main attributes
These attributes are obligatory for each STWR annotation.

| Category | Values                                    | Possible combined values                                                       |
|-----------|------------------------------------------|-------------------------------------------------------------------------|
| type      | direct, freeIndirect, indirect, reported | indirect_freeIndirect                                                   |
| medium    | speech, thought, writing                 | speech_thought, speech_writing, thought_writing, speech_thought_writing |
| id        | _Number_                                   |                                                                         |

The ID refers to the IDs of frame, speaker and intExpr and can also link separated STWR annotations (e.g. direct STWR that is separated by a frame).

## Secondary attributes
These attributes are optional.

| Category | Values                                       |
|-----------|---------------------------------------------|
| level     | _Number_ (if missing, level=1 is implied) |
| non-fact  | yes                                         |
| border    | state, percept, unspec, [feel]              |
| prag      | yes                                         |
| metaph    | yes                                         |

_Note: Value feel for border is no longer part of the annotation guidelines but still appears in some older annotations._ 

# Annotations frame, speaker and intExpr

These annotations only have one obligatory attribut, id (_Number_). This ID links the annotations to each other as well as to one or more STWR annotations.

Speaker annotations can contain more than one ID, if they are are associated with several different STWR annotations. 

Frame annotations can only be linked to STWR annotations with the types direct or indirect. IntExpr annotations can additionally be linked to STWR annotations with the type direct. Speaker annotations can be linked to STWR annotion of any type.

IntExpr annotations only appear within frame annotations or within STWR annotations of the type reported.

Generally, each frame annotation is linked to one IntExpr and one Speaker annotation. However, there are exceptions to this rule:
* There can be several IntExpr annotations for one frame annotation. These are either coordinated elements ("er _bat_ und _bettelte_") or parts of a phrase or a complex verb that are separated ("er _rief_ laut _aus_").
* There can be several Speaker annotationsfor one frame annotation. These are coordinated elements (e.g. several different people).
* There may be frame annotations that have neither Speaker nor IntExpr (if those could not be identified).

# Additional structural remarks
* STWR annotations can be nested. In the beta release, the maximum nesting depth is level=5 (one occurance).
* In very rare cases, Frame annotations can also be nested (one occurance in the beta release).

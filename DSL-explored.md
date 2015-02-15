A FancyPars grammar, consists of a so called Group.

A **Group** can contain in turn either Groups or so called PatternElements.
```D
Group {
  OtherGroup {
    "has_to_match_this_string"
  }
  AnotherGroup {
    "has to match that string"
  }
}
```
**PatternElements** describe the lexical and grammatical pattern of a production.
The easiest of them is the StringElement.

A **StringElement** is just a string that has to be matched.
The String will be a dedicated token, and the lexer will be able to recognize it.
```D
"match me"
```

A **NamedElement** is probably the most common element.
It is akin to Named-Captures in regex.
It consists of a Group name, an optional "[]" to denote multiple following captures, and a capture name to access it.

```D
This called_oneof

That[] called_multipleof
```
 




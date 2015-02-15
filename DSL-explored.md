A FancyPars grammar, consists of a so called Group.

A Group can contain in turn either Groups or so called PatternElements.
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
PatternElements discribe the lexical and grammatical pattern of a production.


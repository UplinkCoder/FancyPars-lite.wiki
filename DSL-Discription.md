Welcome to the FancyPars-lite wiki!

An example looks like this : 
```D
ASTNode {
  Sequence {
    Bool[] bools 
  }

  Bool {
    ? "true" : bool isTrue / "false" 
  }
}
```

This would match the string `"false true false true true false"`

It would produce the following Tree :
```D
auto seq = parse(lex("false true false true false"));
writeln(seq.bools) 
```
would have the output
```D
[Bool(false),Bool(true) ... ]
```

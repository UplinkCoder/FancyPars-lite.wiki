```D
ConfigNode {
  Identifier @internal {
    [a-zA-Z_0-9][] identifier
  } 

  String @internal {
     "\"", char[] string_, "\""
  }   

  HostEntry @internal {
    Identifier name, "=", String host 
  }

  HostConfig {
    "hosts", "{", HostEntry[] hosts : ";", "}"
  }
   
 
}
```
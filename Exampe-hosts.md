```D
ConfigNode {
  Identifier {
    [a-zA-Z_0-9][] identifier
  } 

  String {
     "\"", char[] string_, "\""
  }   

  HostEntry {
    Identifier name, "=", String host 
  }

  HostConfig {
    "hosts", "{", HostEntry[] hosts : ";", "}"
  }
   
 
}
```
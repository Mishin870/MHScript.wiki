You can serialize compiled script to increase loading speed (run it without syntax processing)

## Serialization
```C#
//The last argument specifies whether serialization should be optimized for the client part (c++)
script.serialize(Engine, Stream, false);
```

## DeSerialization
```C#
//The last argument determines whether the script was optimized for the client part
Script script = engine.loadScript(Stream, false);
```

## Example
```C#
using (FileStream stream = new FileStream("test.script", FileMode.Create, FileAccess.Write)) {
	script.serialize(stream);
}
using (FileStream stream = new FileStream("test.script", FileMode.Open, FileAccess.Read)) {
	script = engine.loadScript(stream);
}
```
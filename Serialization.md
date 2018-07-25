You can serialize compiled script to increase loading speed (run it without syntax processing)

## Serialization
```C#
script.serialize(Stream);
```

## DeSerialization
```C#
Script script = engine.loadScript(Stream);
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
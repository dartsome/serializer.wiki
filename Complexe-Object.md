Object like `List`, `Map` or `Datetime` can be serialize/deserialize with `serialier`

## List

### Serialize
```dart
String json = serializer.encode([new Model(), new Model()]);
```
### Deserialize
```dart
List<Model> list = serializer.decode('[{"foo":"bar"}, {"foo":"bar"}]', Model);
```

## Map
```dart
Map<String, Map> map = {"map": new Model().toMap()};
Map<String, Model> decodedMap = serializer.fromMap(map, Map, [String, Model]);
```

## Third party object
You can add rules to convert an object coming from an other library.

### Implement a TypeCodec
```dart
class OtherObjectCodec extends TypeCodec<OtherObject> {
  OtherObject decode(dynamic value) => new OtherObject.decode(value);
  dynamic encode(DateTime value) => value.encode();
}
```

### Add TypeCodec to your serializer
```dart
Serializer serializer = new Serializer.Json();
serializer.addTypeCodec(OtherObject, new OtherObjectCodec())
```

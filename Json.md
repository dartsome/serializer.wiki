# Json

`serializer` implement a Json codec, you have two way to use it
- `new Serializer.Json();`
- `new Serializer.TypeJson();`

`TypeJson()` will add a field `@type` containing the type of the object to every json output.
When you deserialize and the json contain `@type`, you do not have to specified the type of the object you want to deserialize.

```dart
Serializer serializer = new Serializer.TypedJson();
Model model = serializer.decode('{"@type":"Model","foo":"bar"}');
print(model.foo);
```

## JsonObject class

Like the [Serialize class](https://github.com/walletek/serializer/wiki/Getting-Started#serialize-class), JsonObject provide method to help you.
- `String encode()`
- `String toJson()`
- `Map toMap`

And the `serializer` is automatically instantiate.

### Usage
```dart
@serializable
class Model extends JsonObject {
    String foo = "bar";
}

main() {
    Model model = new Model();
    print(model.toJson());
}
```

### Tips
Implement `fromMap` and `fromJson` constructor
```dart
@serializable
class Model extends JsonObject {
    String foo = "bar";

    factory Model.fromMap(Map map) => JsonObject.serializer.fromMap(map, Model);

    factory Model.fromJson(String json) => JsonObject.serializer.decode(map, Model);
}
```


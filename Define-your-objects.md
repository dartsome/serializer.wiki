# Define your Dart class

Your class need to be annotated with `@serializable`, by doing that, `serializer` will be able to reference your class and perform reflection on it.

```dart
@serializable
class Model {
}
```

Every public attributes and getter inside an object will be serialize.

## Ignore
You can ignore an attribute with the `@ignore` annotation, it won't be serialize
```dart
@ignore
String attr;
```

## Rename an attribute
You can change the name of your attribute during the serialization with `@SerializedName(String name)`
```dart
@SerializedName("newName")
String original;
```

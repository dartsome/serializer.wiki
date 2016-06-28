#Getting Started
Easy way to use serializer.

## Installation

### Add serializer to you pubspec
```dart
dependencies:
   reflectable: "^0.5.0"
   serializer: "^0.3.1"

transformers:
- reflectable:
     entry_points: web/main.dart
```
### Get it
```dart
pub get
```
### Import it
```dart
import 'package:serializer/serializer.dart';
```

## Basic Usage
```dart
@serializable
class Model {
    String foo = "bar";
}

main() {
    Serializer serializer = new Serializer.Json();
    Model model = new Model();
    print(serializer.encode(model));
    
    model = serializer.decode('{"foo":"bar"}', Model);
}
```

## Serialize class
The Serialize class provide methods for using `serializer`
- `Map toMap()`
- `String encode()`

### Usage

```dart
@serializable
class Model extends Serialize {
    String foo = "bar";
}

main() {
    Serialize.serializer = new Serializer.Json();
    Model model = new Model();
    print(model.encode());
}
```

ps: see [JsonObject class](https://github.com/walletek/serializer/wiki/Json#jsonobject-class)




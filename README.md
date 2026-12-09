[![Dart](https://github.com/google/tuple.dart/actions/workflows/build.yaml/badge.svg)](https://github.com/google/tuple.dart/actions/workflows/build.yaml)
[![Pub](https://img.shields.io/pub/v/tuple.svg)](https://pub.dev/packages/tuple)
[![package publisher](https://img.shields.io/pub/publisher/tuple.svg)](https://pub.dev/packages/tuple/publisher)

> [!CAUTION]
> This package has been discontinued and is no longer maintained. Please use
> Dart [Records](https://dart.dev/language/records) instead, which cover the
> same use cases with native language support. Existing uses of `package:tuple`
> will continue to work, however this package will not receive further updates.

A library providing a tuple data structure.

## Using Dart Records instead

> Records are an anonymous, immutable, aggregate type. Like other collection
  types, they let you bundle multiple objects into a single object.

```dart
  var record = (123, true);
  print('${record.$1}: ${record.$2}');
```

## Usage example

```dart
const t = Tuple2<String, int>('a', 10);

print(t.item1); // prints 'a'
print(t.item2); // prints '10'
```

```dart
const t1 = Tuple2<String, int>('a', 10);
final t2 = t1.withItem1('c');
// t2 is a new [Tuple2] object with item1 is 'c' and item2 is 10.
```

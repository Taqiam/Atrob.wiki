# Collection Validations
## Max Collection Items

Checks the maximum number of members a set can have

| Parameter     | Type   | Description                         |
| ------------- | ------ | ----------------------------------- |
| maxItems      | `int`  | Collection max items                |
| isRemoveNulls | `bool` | Remove null items before validation |

```csharp
[MaxCollectionItems(5,true)]
public  List<string>? names { get; set; }
```

## Min Collection Items

Checks the minimum number of members a set can have

| Parameter     | Type   | Description                         |
| ------------- | ------ | ----------------------------------- |
| minItems      | `int`  | Collection min items                |
| isRemoveNulls | `bool` | Remove null items before validation |

```csharp
[MinCollectionItems(5,true)]
public  List<string>? names { get; set; }
```

## Range Collection Items

Checks the maximum and minimum number of members a collection can have

| Parameter     | Type   | Description                         |
| ------------- | ------ | ----------------------------------- |
| maxItems      | `int`  | Collection max items                |
| minItems      | `int`  | Collection min items                |
| isRemoveNulls | `bool` | Remove null items before validation |

```csharp
[RangeCollectionItems(10,5,true)]
public  List<string>? names { get; set; }
```

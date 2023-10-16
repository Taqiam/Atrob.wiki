## Max Date

Checks the maximum allowed date value

| Parameter | Type     | Description           |
| --------- | -------- | --------------------- |
| addDays   | `int`    | Add days to now date  |
| maxDate   | `string` | Maximum date allowed  |
| year      | `int`    | Maximum year allowed  |
| month     | `int`    | Maximum month allowed |
| day       | `int`    | Maximum day allowed   |

```csharp
[MaxDate] // Max Date : Now
public DateOnly date { get; set; }
```

```csharp
[MaxDate(5)] // add 5 days to now
public DateOnly date { get; set; }
```

```csharp
[MaxDate("2023/10/14")]
public DateOnly date { get; set; }
```

```csharp
[MaxDate(2023,10,14)]
public DateOnly date { get; set; }
```

## Min Date

Checks the minimum allowed date value

| Parameter | Type     | Description           |
| --------- | -------- | --------------------- |
| addDays   | `int`    | Add days to now date  |
| minDate   | `string` | Minimum date allowed  |
| year      | `int`    | Minimum year allowed  |
| month     | `int`    | Minimum month allowed |
| day       | `int`    | Minimum day allowed   |

```csharp
[MinDate] // Min Date : Now
public DateOnly date { get; set; }
```

```csharp
[MinDate(5)] // add 5 days to now
public DateOnly date { get; set; }
```

```csharp
[MinDate("2023/10/14")]
public DateOnly date { get; set; }
```

```csharp
[MinDate(2023,10,14)]
public DateOnly date { get; set; }
```

## Max Time

Checks the maximum allowed time value

| Parameter  | Type     | Description             |
| ---------- | -------- | ----------------------- |
| addSeconds | `int`    | Add seconds to now time |
| maxTime    | `string` | Maximum date allowed    |
| hour       | `int`    | Maximum hour allowed    |
| minute     | `int`    | Maximum minute allowed  |
| second     | `int`    | Maximum second allowed  |

```csharp
[MaxTime] // Max Time : Now
public TimeOnly time { get; set; }
```

```csharp
[MaxTime(5)] // add 5 seconds to now
public TimeOnly time { get; set; }
```

```csharp
[MaxTime("22:30:15")]
public TimeOnly time { get; set; }
```

```csharp
[MaxTime(22,30,15)]
public TimeOnly time { get; set; }
```

## Min Time

Checks the minimum allowed time value

| Parameter  | Type     | Description             |
| ---------- | -------- | ----------------------- |
| addSeconds | `int`    | Add seconds to now time |
| minTime    | `string` | Minimum date allowed    |
| hour       | `int`    | Minimum hour allowed    |
| minute     | `int`    | Minimum minute allowed  |
| second     | `int`    | Minimum second allowed  |

```csharp
[MinTime] // Min Time : Now
public TimeOnly time { get; set; }
```

```csharp
[MinTime(5)] // add 5 seconds to now
public TimeOnly time { get; set; }
```

```csharp
[MinTime("22:30:15")]
public TimeOnly time { get; set; }
```

```csharp
[MinTime(22,30,15)]
public TimeOnly time { get; set; }
```

## Max Date Time

Checks the maximum allowed time value

| Parameter   | Type     | Description              |
| ----------- | -------- | ------------------------ |
| addDays     | `int`    | Add days to now date     |
| addSeconds  | `int`    | Add seconds to now time  |
| maxDateTime | `string` | Maximum dateTime allowed |
| year        | `int`    | Maximum year allowed     |
| month       | `int`    | Maximum month allowed    |
| day         | `int`    | Maximum day allowed      |
| hour        | `int`    | Maximum hour allowed     |
| minute      | `int`    | Maximum minute allowed   |
| second      | `int`    | Maximum second allowed   |

```csharp
[MaxDateTime] // Max DateTime : Now
public DateTime dateTime { get; set; }
```

```csharp
[MaxDateTime(10,5)] // add 10 days and 5 seconds to now
public DateTime dateTime { get; set; }
```

```csharp
[MaxDateTime("2023/10/14 22:30:15")]
public DateTime dateTime { get; set; }
```

```csharp
[MaxDateTime(2023,10,14,22,30,15)]
public DateTime dateTime { get; set; }
```

## Min Date Time

Checks the minimum allowed time value

| Parameter   | Type     | Description              |
| ----------- | -------- | ------------------------ |
| addDays     | `int`    | Add days to now date     |
| addSeconds  | `int`    | Add seconds to now time  |
| maxDateTime | `string` | Minimum dateTime allowed |
| year        | `int`    | Minimum year allowed     |
| month       | `int`    | Minimum month allowed    |
| day         | `int`    | Minimum day allowed      |
| hour        | `int`    | Minimum hour allowed     |
| minute      | `int`    | Minimum minute allowed   |
| second      | `int`    | Minimum second allowed   |

```csharp
[MinDateTime] // Min DateTime : Now
public DateTime dateTime { get; set; }
```

```csharp
[MinDateTime(10,5)] // add 10 days and 5 seconds to now
public DateTime dateTime { get; set; }
```

```csharp
[MinDateTime("2023/10/14 22:30:15")]
public DateTime dateTime { get; set; }
```

```csharp
[MinDateTime(2023,10,14,22,30,15)]
public DateTime dateTime { get; set; }
```
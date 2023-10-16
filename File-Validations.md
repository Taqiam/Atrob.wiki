# File Validations

## File Required

Checks that the file is imported and that the imported file is not an empty file (0 bytes).

```csharp
[FileRequired]
public IFormFile? File { get; set; }
```

## File Not Empty

Checks that the imported file is not empty (0 bytes).

> The difference with FileRequired is that it is not mandatory to import the file.

```csharp
[FileNotEmpty]
public IFormFile? File { get; set; }
```

## Max File Size

Checks that the file size does not exceed the specified value.

| Parameter       | Type                | Description                                                                                                    |
| --------------- | ------------------- | -------------------------------------------------------------------------------------------------------------- |
| maxFileSize     | `long`              | Maximum file size allowed                                                                                      |
| unit            | enum `FileSizeUnit` | File size unit (byte,Kilobyte,...)                                                                             |
| unitDisplayName | `string?`           | File size unit to display in error message, If you pass null, it will show the `FileSizeUnit` in Error Message |

```csharp
[MaxFileSize(100,Enums.FileSizeUnit.Kilobyte,"KB")]
public IFormFile? File { get; set; }
```

## Min File Size

Checks that the file size is not less than the specified value

| Parameter       | Type                | Description                                                                                                    |
| --------------- | ------------------- | -------------------------------------------------------------------------------------------------------------- |
| minFileSize     | `long`              | Minimum file size allowed                                                                                      |
| unit            | enum `FileSizeUnit` | File size unit (byte,Kilobyte,...)                                                                             |
| unitDisplayName | `string?`           | File size unit to display in error message, If you pass null, it will show the `FileSizeUnit` in Error Message |

```csharp
[MinFileSize(100,Enums.FileSizeUnit.Kilobyte,"KB")]
public IFormFile? File { get; set; }
```

## Range File Size

Checks if the file size is within the specified range

| Parameter       | Type                | Description                                                                                                    |
| --------------- | ------------------- | -------------------------------------------------------------------------------------------------------------- |
| maxFileSize     | `long`              | Maximum file size allowed                                                                                      |
| minFileSize     | `long`              | Minimum file size allowed                                                                                      |
| unit            | enum `FileSizeUnit` | File size unit (byte,Kilobyte,...)                                                                             |
| unitDisplayName | `string?`           | File size unit to display in error message, If you pass null, it will show the `FileSizeUnit` in Error Message |

```csharp
[[RangeFileSize(500,50,Enums.FileSizeUnit.Kilobyte,"KB")]]
public IFormFile? File { get; set; }
```

## Allowed File Extensions

Checks that the `ContentType` of the imported file is one of the allowed `ContentTypes`

| Parameter           | Type              | Description                                                                                                    |
| ------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------- |
| isExtension         | `bool`            | If you want to enter the file extension instead of the content type                                            |
| allowedContentTypes | params `string[]` | Allowed content types (if you set isExtension to true, you can enter file extensions with dot and without dot) |

```csharp
[AllowedFileExtensions(false,new[] { "image/png","image/jpeg" })]
public IFormFile? File { get; set; }
```

```csharp
[AllowedFileExtensions(true,new[] { ".png","jpeg" })]
public IFormFile? File { get; set; }
```

## Not Allowed File Extensions

Checks that the `ContentType` of the imported file is not one of the illegal `ContentTypes`.

| Parameter              | Type              | Description                                                                                                        |
| ---------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| isExtension            | `bool`            | If you want to enter the file extension instead of the content type                                                |
| notAllowedContentTypes | params `string[]` | Not allowed content types (if you set isExtension to true, you can enter file extensions with dot and without dot) |

```csharp
[NotAllowedFileExtensions(false,new[] { "image/png","image/jpeg" })]
public IFormFile? File { get; set; }
```

```csharp
[NotAllowedFileExtensions(true,new[] { ".png","jpeg" })]
public IFormFile? File { get; set; }
```
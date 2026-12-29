---
title: "VectorLayer.Convert"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Преобразует слой в другой формат."
type: docs
weight: 220
url: /ru/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Преобразовать слой в другой формат.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Путь к слою, который будет преобразован. |
| sourceDriver | FileDriver | Драйвер формата для исходного слоя. |
| destinationPath | String | Путь к слою, который будет создан в результате преобразования. |
| destinationDriver | FileDriver | Драйвер формата для целевого слоя. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Один из путей имеет значение `null`. |

### См. также

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Преобразовать слой в другой формат.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | AbstractPath | Путь к слою, который будет преобразован. |
| sourceDriver | FileDriver | Драйвер формата для исходного слоя. |
| destinationPath | AbstractPath | Путь к слою, который будет создан в результате преобразования. |
| destinationDriver | FileDriver | Драйвер формата для целевого слоя. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Один из путей имеет значение `null`. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Преобразовать слой в другой формат.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Путь к слою, который будет преобразован. |
| sourceDriver | FileDriver | Драйвер формата для исходного слоя. |
| destinationPath | String | Путь к слою, который будет создан в результате преобразования. |
| destinationDriver | FileDriver | Драйвер формата для целевого слоя. |
| параметры | ConversionOptions | Параметры процедуры преобразования. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Один из путей имеет значение `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система координат, указанная в *options*, не поддерживается *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Преобразование геометрии объектов из исходной системы координат в целевую систему координат не удалось. |

### См. также

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Преобразовать слой в другой формат.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | AbstractPath | Путь к слою, который будет преобразован. |
| sourceDriver | FileDriver | Драйвер формата для исходного слоя. |
| destinationPath | AbstractPath | Путь к слою, который будет создан в результате преобразования. |
| destinationDriver | FileDriver | Драйвер формата для целевого слоя. |
| параметры | ConversionOptions | Параметры процедуры преобразования. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Один из путей имеет значение `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система координат, указанная в *options*, не поддерживается *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Преобразование геометрии объектов из исходной системы координат в целевую систему координат не удалось. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



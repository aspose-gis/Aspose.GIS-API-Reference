---
title: "FeaturesSequence.SaveTo"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FeaturesSequence. Сохраняет последовательность объектов в слой"
type: docs
weight: 50
url: /ru/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Сохраняет последовательность объектов в слой.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| destinationPath | String | Путь к выходному слою. |
| destinationDriver | FileDriver | Драйвер формата для выходного слоя. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Любой аргумент равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Преобразование геометрии объектов из исходной системы координат в целевую систему координат не удалось. |

### См. также

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Сохраняет последовательность объектов в слой.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| destinationPath | AbstractPath | Путь к выходному слою. |
| destinationDriver | FileDriver | Драйвер формата для выходного слоя. |

### Исключения

| исключение | условие |
| --- | --- |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Преобразование геометрии объектов из исходной системы координат в целевую систему координат не удалось. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Сохраняет последовательность объектов в слой.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| destinationPath | String | Путь к выходному слою. |
| destinationDriver | FileDriver | Драйвер формата для выходного слоя. |
| параметры | SavingOptions | Параметры процедуры сохранения. |

### Исключения

| исключение | условие |
| --- | --- |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Преобразование геометрии объектов из исходной системы координат в целевую систему координат не удалось. |
| NotSupportedException | Система координат, указанная в *options*, не поддерживается *destinationDriver*. |

### См. также

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Сохраняет последовательность объектов в слой.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| destinationPath | AbstractPath | Путь к выходному слою. |
| destinationDriver | FileDriver | Драйвер формата для выходного слоя. |
| параметры | SavingOptions | Параметры процедуры сохранения. |

### Исключения

| исключение | условие |
| --- | --- |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Преобразование геометрии объектов из исходной системы координат в целевую систему координат не удалось. |
| NotSupportedException | Система координат, указанная в *options*, не поддерживается *destinationDriver*. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)



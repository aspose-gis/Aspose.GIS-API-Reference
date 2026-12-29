---
title: "Dataset.CreateLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Dataset. Создаёт новый векторный слой и открывает его для добавления"
type: docs
weight: 70
url: /ru/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Создаёт новый векторный слой и открывает его для добавления.

```csharp
public virtual VectorLayer CreateLayer()
```

### Возвращаемое значение

Открытый для записи [`VectorLayer`](../../vectorlayer/).

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Создаёт новый векторный слой и открывает его для добавления.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Пространственная система координат нового слоя. |

### Возвращаемое значение

Открытый для записи [`VectorLayer`](../../vectorlayer/).

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Создаёт новый векторный слой и открывает его для добавления.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| параметры | DriverOptions | Параметры открытия. |
| spatialReferenceSystem | SpatialReferenceSystem | Пространственная система координат нового слоя. |

### Возвращаемое значение

Открытый для записи [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Создание слоёв не поддерживается для этого набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| [GisException](../../gisexception/) | Ошибка при создании слоя. |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Создаёт новый векторный слой с указанным именем и открывает его для добавления.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя слоя. |
| spatialReferenceSystem | SpatialReferenceSystem | Пространственная система координат нового слоя. |

### Возвращаемое значение

Открытый для записи [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Создание слоёв не поддерживается для этого набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| [GisException](../../gisexception/) | Ошибка при создании слоя. |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Создаёт новый векторный слой с указанным именем и открывает его для добавления.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя слоя. |
| параметры | DriverOptions | Параметры открытия. |
| spatialReferenceSystem | SpatialReferenceSystem | Пространственная система координат нового слоя. |

### Возвращаемое значение

Открытый для записи [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Создание слоёв не поддерживается для этого набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| [GisException](../../gisexception/) | Ошибка при создании слоя. |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)



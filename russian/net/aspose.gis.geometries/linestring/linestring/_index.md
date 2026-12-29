---
title: "LineString.LineString"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Конструктор LineString. Инициализирует новый экземпляр класса LineString"
type: docs
weight: 10
url: /ru/net/aspose.gis.geometries/linestring/linestring/
---
## LineString() {#constructor}

Инициализирует новый экземпляр класса [`LineString`](../).

```csharp
public LineString()
```

### См. также

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(IEnumerable&lt;IPoint&gt;) {#constructor_2}

Инициализирует новый экземпляр класса [`LineString`](../).

```csharp
public LineString(IEnumerable<IPoint> collection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| коллекция | IEnumerable`1 | Коллекция точек. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Любая точка пуста (ее [`IsEmpty`](../../igeometry/isempty/) равно `true`). |

### См. также

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(ILineString) {#constructor_1}

Инициализирует новый экземпляр класса [`LineString`](../).

```csharp
public LineString(ILineString other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | ILineString | Другая линия, из которой копировать данные. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* interface [ILineString](../../ilinestring/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)



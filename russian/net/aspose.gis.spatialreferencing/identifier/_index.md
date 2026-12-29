---
title: "Класс Identifier"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.SpatialReferencing.Identifier. Представляет идентификатор — ссылку на внешнее описание объекта. Если вы создаёте СКП из WKT, Identifier соответствует ключевому слову AUTHORITY."
type: docs
weight: 4610
url: /ru/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Представляет идентификатор — ссылку на внешнее описание объекта. Если вы создаёте СКП из WKT, `Identifier` соответствует ключевому слову "AUTHORITY".

```csharp
public class Identifier : IEquatable<Identifier>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Identifier](identifier/)(string, string) | Создать новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Имя организации, предоставившей [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/). |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Уникальный способ представления объекта в рамках [`AuthorityName`](./authorityname/). |

## Методы

| Имя | Описание |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Создаёт новый Identifier, представляющий EPSG‑идентификатор с кодом *epsgCode*. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Указывает, равен ли текущий объект другому объекту того же типа. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Если этот объект представляет действительный EPSG‑идентификатор (например, имя организации "EPSG" и уникальный идентификатор организации является целым числом) — возвращает его. В противном случае — возвращает -1. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Служит функцией хеширования по умолчанию. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Реализует оператор ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Реализует оператор !=. |

## Примеры

Система пространственных координат WGS 84 имеет код EPSG 4326, поэтому она может содержать идентификатор:

```csharp
new  {  = "EPSG",  = 4326 };
```

Эллипсоид WGS 84 имеет код EPSG 7030, и он может содержать идентификатор:

```csharp
new  {  = "EPSG",  = 7030 };
```

### См. также

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



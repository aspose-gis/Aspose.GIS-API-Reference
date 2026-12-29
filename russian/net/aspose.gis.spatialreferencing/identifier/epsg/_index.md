---
title: "Identifier.Epsg"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Identifier. Создаёт новый Identifier, представляющий EPSG-идентификатор с кодом epsgCode"
type: docs
weight: 20
url: /ru/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

Создаёт новый Identifier, представляющий EPSG‑идентификатор с кодом *epsgCode*.

```csharp
public static Identifier Epsg(int epsgCode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| epsgCode | Int32 | Код EPSG. |

### Возвращаемое значение

Новый идентификатор с [`AuthorityName`](../authorityname/) "EPSG" и [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode*. Если *epsgCode* меньше 0, вернуть `null`;

### См. также

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)



---
title: "GeometryCollection.Add"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeometryCollection 메서드. 지정된 지오메트리를 컬렉션에 추가합니다"
type: docs
weight: 110
url: /ko/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

지정된 지오메트리를 컬렉션에 추가합니다.

```csharp
public void Add(IGeometry geometry)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 지오메트리 | IGeometry | 추가할 기하학. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 이 컬렉션은 해당 유형의 기하학을 허용하지 않습니다. |
| ArgumentException | `[SpatialReferenceSystem](../../igeometry/spatialreferencesystem/)`와 인수의 [SpatialReferenceSystem](../spatialreferencesystem/)은 모두 `null`이 아니며 서로 같지 않습니다. |

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)



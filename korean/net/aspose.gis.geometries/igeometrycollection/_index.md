---
title: "인터페이스 IGeometryCollection"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Geometries.IGeometryCollection 인터페이스. IGeometryCollection은 하나 이상의 기하 객체를 포함하는 컬렉션인 IGeometry입니다."
type: docs
weight: 2790
url: /ko/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

`IGeometryCollection`은 하나 이상의 기하 객체를 포함하는 컬렉션인 [`IGeometry`](../igeometry/)입니다.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | 이 컬렉션에 포함된 지오메트리 수를 가져옵니다. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | 지정된 인덱스의 [`IGeometry`](../igeometry/)을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | 이 컬렉션의 표면 중 하나에 반드시 존재하는 점을 찾습니다. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | 이 기하의 선으로 표현된 폴리곤을 가져옵니다. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | 이 기하의 편집 가능한 복사본을 가져옵니다. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | 기본 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | 지정된 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다. |

### 또 보기

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



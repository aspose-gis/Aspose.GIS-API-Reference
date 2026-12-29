---
title: "인터페이스 ICurve"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Geometries.ICurve 인터페이스. ICurve 유형에 대한 인터페이스는 점의 시퀀스입니다."
type: docs
weight: 2760
url: /ko/net/aspose.gis.geometries/icurve/
---
## ICurve interface

하나의 인터페이스는 `ICurve` 유형에 대해 점의 시퀀스입니다.

```csharp
public interface ICurve : IGeometry
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [EndPoint](../../aspose.gis.geometries/icurve/endpoint/) { get; } | 곡선의 끝점 복사본을 반환합니다. |
| [IsClosed](../../aspose.gis.geometries/icurve/isclosed/) { get; } | 곡선이 닫혔는지 여부를 나타내는 값을 가져옵니다. 곡선은 시작점이 끝점과 같으면 닫힌 것입니다. |
| [StartPoint](../../aspose.gis.geometries/icurve/startpoint/) { get; } | 곡선의 시작점 복사본을 반환합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icurve/toeditable/)() | 이 기하의 편집 가능한 복사본을 가져옵니다. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry)() | 기본 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry_1)(double) | 지정된 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다. |

### 또 보기

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



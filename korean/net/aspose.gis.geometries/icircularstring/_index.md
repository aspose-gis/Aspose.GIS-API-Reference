---
title: "인터페이스 ICircularString"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Geometries.ICircularString 인터페이스. 점들 사이에 원형 보간을 갖는 다중 정점 곡선입니다."
type: docs
weight: 2740
url: /ko/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

점들 사이에 원형 보간을 적용한 다중 정점 곡선입니다.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## 메서드

| 이름 | 설명 |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | 이 기하의 편집 가능한 복사본을 가져옵니다. |

## 비고

`CircularString`은 끝과 끝이 연결된 하나 이상의 원호 구간으로 구성됩니다. 처음 세 점이 첫 번째 구간을 정의합니다. 첫 번째 점은 호의 시작점입니다. 두 번째 점은 시작점이나 끝점이 아닌 호상의 중간 점입니다. 세 번째 점은 호의 끝점입니다. 이후 구간은 중간점과 끝점만으로 정의되며, 시작점은 이전 구간의 끝점으로 암시적으로 정의됩니다.

### 또 보기

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



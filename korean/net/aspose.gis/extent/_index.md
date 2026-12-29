---
title: "클래스 Extent"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Extent 클래스. 2차원 공간 경계 상자"
type: docs
weight: 1610
url: /ko/net/aspose.gis/extent/
---
## Extent class

2차원 공간 경계 상자.

```csharp
public class Extent : IEquatable<Extent>
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Extent](extent/#constructor)() | 새 인스턴스를 생성합니다. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | 새 인스턴스를 생성합니다. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | 범위의 중심. |
| [Height](../../aspose.gis/extent/height/) { get; } | 범위의 높이. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | 이 `Extent`가 유효한지 여부를 결정합니다. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | `[`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)`는 이 범위와 연결됩니다. [`SpatialReferenceSystem`](./spatialreferencesystem/)를 알 수 없는 경우 `null`일 수 있습니다. 서로 다른 공간 참조 시스템 간에 범위를 변환하려면 [`GetTransformed`](./gettransformed/)를 사용하십시오. |
| [Width](../../aspose.gis/extent/width/) { get; } | 범위의 너비. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | X 좌표의 최대값. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | X 좌표의 최소값. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Y 좌표의 최대값. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Y 좌표의 최소값. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | 이 인스턴스를 복제합니다. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | 이 범위가 인수를 포함하는지 여부를 결정합니다. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | 이 범위가 인수를 포함하는지 여부를 결정합니다. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | 이 범위가 인수로 정의된 좌표를 포함하는지 여부를 결정합니다. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | 현재 객체가 동일한 유형의 다른 객체와 같은지 여부를 나타냅니다. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | 지정된 객체가 현재 객체와 같은지 여부를 확인합니다. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | 기본 해시 함수로 사용됩니다. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | 이 범위를 포함하는 지정된 [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)의 새 범위를 반환합니다. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | 이 범위를 확장하여 인수를 포함하도록 합니다. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | 이 범위를 확장하여 지정된 점을 포함하도록 합니다. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | X 축을 따라 이 범위를 확장하여 지정된 값을 포함하도록 합니다. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Y 축을 따라 이 범위를 확장하여 지정된 값을 포함하도록 합니다. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | 이 범위가 인수와 교차하는지 여부를 결정합니다. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | 이 범위가 인수와 교차하는지 여부를 결정합니다. |
| [Normalize](../../aspose.gis/extent/normalize/)() | [`Width`](./width/)가 음수인 경우 [`XMin`](./xmin/)와 [`XMax`](./xmax/)를 교환하고, [`Height`](./height/)가 음수인 경우 [`YMin`](./ymin/)와 [`YMax`](./ymax/)를 교환합니다. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | 이 범위를 나타내는 사각형 폴리곤으로 변환합니다. |
| override [ToString](../../aspose.gis/extent/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| [operator ==](../../aspose.gis/extent/op_equality/) | '==' 연산자를 구현합니다. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | '!=' 연산자를 구현합니다. |

### 또 보기

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



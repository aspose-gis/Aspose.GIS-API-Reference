---
title: "구조체 Measurement"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.Measurement 구조체. 렌더 측정을 나타내는 숫자"
type: docs
weight: 4190
url: /ko/net/aspose.gis.rendering/measurement/
---
## Measurement structure

렌더 측정을 나타내는 숫자.

```csharp
public struct Measurement
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Measurement](measurement/)(double, Unit) | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| static [Zero](../../aspose.gis.rendering/measurement/zero/) { get; } | 길이가 0인 측정값. |
| [Unit](../../aspose.gis.rendering/measurement/unit/) { get; } | 측정 단위입니다. |
| [Value](../../aspose.gis.rendering/measurement/value/) { get; } | 측정값의 길이를 나타내는 숫자. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [Inches](../../aspose.gis.rendering/measurement/inches/)(double) | 인치 단위 길이를 나타내는 새로운 `Measurement` 인스턴스를 반환합니다. |
| static [MapUnits](../../aspose.gis.rendering/measurement/mapunits/)(double) | 지도 공간 기준 단위로 길이를 나타내는 새로운 `Measurement` 인스턴스를 반환합니다. |
| static [MetersOnEarth](../../aspose.gis.rendering/measurement/metersonearth/)(double) | 지구상의 미터 단위 길이를 나타내는 새로운 `Measurement` 인스턴스를 반환합니다. |
| static [Millimeters](../../aspose.gis.rendering/measurement/millimeters/)(double) | 밀리미터 단위 길이를 나타내는 새로운 `Measurement` 인스턴스를 반환합니다. |
| static [Pixels](../../aspose.gis.rendering/measurement/pixels/)(double) | 픽셀 단위 길이를 나타내는 새로운 `Measurement` 인스턴스를 반환합니다. |
| static [Points](../../aspose.gis.rendering/measurement/points/)(double) | 포인트 단위 길이를 나타내는 새로운 `Measurement` 인스턴스를 반환합니다. |
| override [ToString](../../aspose.gis.rendering/measurement/tostring/)() | 이 인스턴스를 문자열로 변환하여 반환합니다. |
| [operator /](../../aspose.gis.rendering/measurement/op_division/) | 측정값을 인수로 나눕니다. |
| [implicit operator](../../aspose.gis.rendering/measurement/op_implicit/) | 픽셀 단위 길이를 나타내는 새로운 `Measurement` 인스턴스를 반환합니다. |
| [operator *](../../aspose.gis.rendering/measurement/op_multiply/) | 측정값을 인수로 곱합니다. |

### 또 보기

* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)



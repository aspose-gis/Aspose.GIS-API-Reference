---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "TopoJsonOptions 속성. 출력 TopoJSON에서 좌표를 양자화하고 아크를 델타 인코딩하는 데 사용할 양자화 번호를 지정합니다."
type: docs
weight: 50
url: /ko/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

출력 TopoJSON에서 좌표를 양자화하고 호를 델타 인코딩하는 데 사용할 양자화 번호를 지정합니다.

```csharp
public int? QuantizationNumber { get; set; }
```

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 인수가 2보다 작습니다. |

## 비고

이 옵션은 쓰기 옵션이며 - 읽기에 영향을 주지 않습니다. 이 옵션은 [`Transform`](../transform/)과 상호 배타적이며 - 두 옵션 중 하나만 `null`이 아닐 수 있습니다. 이 옵션이 `null`이 아니면 - 출력 TopoJSON 좌표가 지정된 양자화 번호로 양자화되고 아크가 델타 인코딩됩니다. 양자화 번호는 결과 양자화 좌표에서 차원당 표현 가능한 최대 값 수를 결정하며; 일반적으로 10의 거듭제곱이 선택됩니다. 기본값은 `null`입니다.

### 또 보기

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)



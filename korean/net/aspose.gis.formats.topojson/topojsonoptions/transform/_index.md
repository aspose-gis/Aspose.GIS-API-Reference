---
title: "TopoJsonOptions.Transform"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "TopoJsonOptions 속성. 출력 TopoJSON에서 좌표를 양자화하고 아크를 델타 인코딩하는 데 사용할 변환 객체를 지정합니다."
type: docs
weight: 60
url: /ko/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

출력 TopoJSON에서 좌표를 양자화하고 호를 델타 인코딩하는 데 사용할 변환 객체를 지정합니다.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## 비고

이 옵션은 쓰기 옵션이며 - 읽기에 영향을 주지 않습니다. 이 옵션은 [`QuantizationNumber`](../quantizationnumber/)과 상호 배타적이며 - 두 옵션 중 하나만 `null`이 아닐 수 있습니다. 이 옵션이 `null`이 아니면 - 출력 TopoJSON 좌표가 지정된 변환 객체로 양자화되고 아크가 델타 인코딩됩니다. 변환 객체에 대한 자세한 내용은 TopoJSON 사양을 참조하십시오. 기본값은 `null`입니다.

### 또 보기

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)



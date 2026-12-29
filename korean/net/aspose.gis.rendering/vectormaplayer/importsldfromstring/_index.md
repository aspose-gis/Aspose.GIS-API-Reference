---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorMapLayer 메서드. 지정된 Styled Layer Descriptor 문자열에서 스타일을 가져옵니다"
type: docs
weight: 70
url: /ko/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

지정된 Styled Layer Descriptor 문자열에서 스타일을 가져옵니다.

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor. |
| 옵션 | SldImportOptions | 가져오기 옵션. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| XmlException | XML을 구문 분석하는 중 오류가 발생했습니다. |
| FormatException | XML에서 SLD 스타일을 찾을 수 없습니다. |

## 비고

이 메서드는 [`Symbolizer`](../symbolizer/) 속성의 값을 덮어씁니다.

### 또 보기

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)



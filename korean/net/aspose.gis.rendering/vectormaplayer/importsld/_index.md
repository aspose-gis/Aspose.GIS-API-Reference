---
title: "VectorMapLayer.ImportSld"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorMapLayer 메서드. 지정된 경로에 위치한 Styled Layer Descriptor 파일에서 스타일을 가져옵니다"
type: docs
weight: 60
url: /ko/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

지정된 경로에 있는 Styled Layer Descriptor 파일에서 스타일을 가져옵니다.

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | Styled Layer Descriptor 파일 경로. |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

지정된 경로에 있는 Styled Layer Descriptor 파일에서 스타일을 가져옵니다.

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | Styled Layer Descriptor 파일 경로. |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)



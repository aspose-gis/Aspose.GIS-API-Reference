---
title: "GmlOptions.SchemaLocation"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GmlOptions 속성. 공백으로 구분된 URI 쌍 목록입니다. 각 쌍의 첫 번째 URI는 네임스페이스의 URI이며, 두 번째 URI는 해당 네임스페이스의 XML 스키마 경로입니다. null로 설정하면 GmlDriver가 문서의 루트 요소에서 schemaLocation을 읽으려고 시도합니다. 기본값은 null입니다."
type: docs
weight: 50
url: /ko/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

공백으로 구분된 URI 쌍 목록입니다. 각 쌍의 첫 번째 URI는 네임스페이스의 URI이고, 두 번째 URI는 해당 네임스페이스의 XML 스키마 경로입니다. `null`로 설정하면 [`GmlDriver`](../../gmldriver/)가 문서의 루트 요소에서 schemaLocation을 읽으려고 시도합니다. 기본값은 `null`입니다.

```csharp
public string SchemaLocation { get; set; }
```

## 비고

Aspose.GIS는 GML 파일의 XML 스키마를 사용하여 [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/)을 생성합니다. 기본적으로 스키마 위치는 schemaLocation 속성에서 추출됩니다. 해당 속성이 없거나 잘못된 위치를 가리키면 Aspose.GIS가 GML 파일을 읽지 못합니다. 이 경우 이 옵션을 설정하여 Aspose.GIS가 스키마를 로드할 수 있도록 합니다.

## 예제

"http://site.com/namespace http://site.com/schema.xsd"

### 또 보기

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



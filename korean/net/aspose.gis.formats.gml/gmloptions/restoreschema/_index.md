---
title: "GmlOptions.RestoreSchema"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GmlOptions 속성. XML 스키마가 없거나 로드할 수 없는 Gml 파일에서 Aspose.GIS가 속성을 구문 분석하도록 허용되는지 여부를 결정합니다. true로 설정하면 Aspose.GIS 리더는 XML 스키마의 존재를 요구하지 않습니다. 기본값은 false입니다."
type: docs
weight: 40
url: /ko/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

XML 스키마가 없거나 로드할 수 없는 Gml 파일의 속성을 Aspose.GIS가 파싱하도록 허용되는지 여부를 결정합니다. `true`로 설정하면 Aspose.GIS 리더는 XML 스키마의 존재를 요구하지 않습니다. 기본값은 `false`입니다.

```csharp
public bool RestoreSchema { get; set; }
```

## 비고

드라이버는 파일을 스캔하고 “알려진” 객체를 찾아 조직을 파악함으로써 피처 클래스와 관련 속성을 자동으로 구문 분석하려 시도합니다. 이 접근 방식은 오류가 발생하기 쉬우나, 연관된 XML 스키마가 손실되었거나 인터넷에서 로드할 수 없더라도 GML 파일에서 작동한다는 장점이 있습니다.

### 또 보기

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



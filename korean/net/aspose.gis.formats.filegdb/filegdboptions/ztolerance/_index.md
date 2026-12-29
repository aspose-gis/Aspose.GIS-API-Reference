---
title: "FileGdbOptions.ZTolerance"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileGdbOptions 속성. Z 스냅핑 허용오차"
type: docs
weight: 110
url: /ko/net/aspose.gis.formats.filegdb/filegdboptions/ztolerance/
---
## FileGdbOptions.ZTolerance property

Z 스냅 허용 오차.

```csharp
public double? ZTolerance { get; set; }
```

## 비고

이 옵션은 생성 옵션이며 읽기 및 편집에 영향을 주지 않습니다. 이 매개변수는 고급 ArcGIS 기능에 사용되는 스냅핑 허용오차를 제어합니다. Aspose.GIS 동작에는 영향을 주지 않지만 ArcGIS에서 사용할 수 있습니다. 매개변수의 단위는 공간 기준 시스템의 단위와 동일합니다. `null` 로 설정하면 기본값이 사용됩니다. 공간 기준 시스템이 알려지지 않았거나 차원이 3보다 적으면 기본값은 0.001 입니다. 공간 기준 시스템이 3차원인 경우 기본값은 0.001 미터를 세 번째 차원의 단위로 변환한 값입니다.

### 또 보기

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



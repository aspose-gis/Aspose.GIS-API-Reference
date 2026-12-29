---
title: "FileGdbOptions.XYTolerance"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileGdbOptions 속성. X 및 Y 스냅핑 허용오차"
type: docs
weight: 100
url: /ko/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

X 및 Y 스냅 허용 오차.

```csharp
public double? XYTolerance { get; set; }
```

## 비고

이는 생성 옵션이며 읽기 및 편집에 영향을 주지 않습니다. 이 매개변수는 고급 ArcGIS 기능에 사용되는 스냅핑 허용오차를 제어합니다. Aspose.GIS 동작에는 영향을 주지 않지만 ArcGIS에서 사용할 수 있습니다. 매개변수의 단위는 공간 기준 시스템의 단위와 같습니다. `null` 로 설정하면 기본값이 사용됩니다. 기본값은 공간 기준 시스템에 따라 달라지며, 지리 시스템의 경우 0.000000008983153도, 투영 시스템의 경우 0.001미터(값은 공간 기준 시스템 단위로 변환됨)입니다. 공간 기준 시스템을 알 수 없는 경우 기본값은 0.001입니다.

### 또 보기

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



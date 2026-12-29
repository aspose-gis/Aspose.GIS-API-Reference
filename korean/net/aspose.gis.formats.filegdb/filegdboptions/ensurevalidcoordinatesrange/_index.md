---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileGdbOptions 속성. 좌표가 유효 범위 내에 있어야 하는지 여부"
type: docs
weight: 30
url: /ko/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

좌표가 유효 범위에 있어야 하는지 여부.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## 비고

이 옵션은 생성 옵션이며 읽기 및 편집에 영향을 주지 않습니다. `true` 로 설정하면 유효 범위를 벗어난 좌표 값을 쓰려고 할 때 예외가 발생합니다. `false` 로 설정하면 해당 좌표가 조용히 기록됩니다. 유효 범위는 [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/)에 의해 정의됩니다. 좌표 정밀도 그리드에서 유효 범위가 어떻게 결정되는지 보려면 [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) 문서를 참조하십시오. 기본값은 `false` 입니다.

### 또 보기

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



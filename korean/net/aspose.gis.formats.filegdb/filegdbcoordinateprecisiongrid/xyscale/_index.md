---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileGdbCoordinatePrecisionGrid 속성. X 및 Y 좌표의 스케일을 가져오거나 설정합니다. null 로 설정하면 기본값이 사용됩니다."
type: docs
weight: 60
url: /ko/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

X 및 Y 좌표의 스케일을 가져오거나 설정합니다. `null` 로 설정하면 기본값이 사용됩니다.

```csharp
public double? XYScale { get; set; }
```

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 인수가 양수가 아닙니다. |

## 비고

기본값은 지리적 [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)을 가진 [`VectorLayer`](../../../aspose.gis/vectorlayer/)의 경우 `1e9`이며, 투영된 [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)을 가진 [`VectorLayer`](../../../aspose.gis/vectorlayer/)의 경우 `XYScale = 1 / XYTolerance * 10` 입니다.

### 또 보기

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)



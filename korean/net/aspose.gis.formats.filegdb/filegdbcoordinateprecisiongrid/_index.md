---
title: "클래스 FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid 클래스. FileGDB 레이어 내부의 좌표 정밀도 그리드"
type: docs
weight: 1840
url: /ko/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

FileGDB 레이어 내부의 좌표 정밀도 그리드입니다.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | 기본 생성자. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | M 좌표의 원점을 가져오거나 설정합니다. `null` 로 설정하면 기본값이 사용됩니다. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | M 좌표의 스케일을 가져오거나 설정합니다. `null` 로 설정하면 기본값이 사용됩니다. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | X 좌표의 원점을 가져오거나 설정합니다. `null` 로 설정하면 기본값이 사용됩니다. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | X 및 Y 좌표의 스케일을 가져오거나 설정합니다. `null` 로 설정하면 기본값이 사용됩니다. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Y 좌표의 원점을 가져오거나 설정합니다. `null` 로 설정하면 기본값이 사용됩니다. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Z 좌표의 원점을 가져오거나 설정합니다. `null` 로 설정하면 기본값이 사용됩니다. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Z 좌표의 스케일을 가져오거나 설정합니다. `null` 로 설정하면 기본값이 사용됩니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | `FileGdbCoordinatePrecisionGrid` 를 새로 생성하여 사각형 내의 모든 값이 표현될 수 있도록 합니다. |

## 비고

좌표 정밀도 그리드는 FileGDB 레이어에서 좌표의 유효 영역과 해상도를 정의합니다. 원점은 공간에서 좌표 정밀도 그리드의 경로를 정의합니다. 스케일은 해상도를 정의합니다(스케일이 클수록 더 정밀한 값이 기록됩니다). 정밀도 그리드는 좌표 값의 유효 범위를 지정합니다:

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

[`VectorLayer`](../../aspose.gis/vectorlayer/)의 모든 좌표는 이 범위 내에 있어야 합니다. 범위를 벗어난 좌표는 이후 읽기 오류를 일으키고 ArcGIS에서 잘못 처리될 수 있습니다. 속성을 지정하지 않으면(`null` 유지) 기본값이 사용됩니다. 기본값은 [`VectorLayer`](../../aspose.gis/vectorlayer/)의 [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)에 따라 달라집니다. 지리적 [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)의 기본값은 다음과 같습니다:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

투영된 [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/)의 기본값은 다음과 같습니다:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

`XYTolerance`, `ZTolerance` 및 `MTolerance`는 [`FileGdbOptions`](../filegdboptions/)의 값입니다.

### 또 보기

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)



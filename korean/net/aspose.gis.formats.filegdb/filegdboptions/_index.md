---
title: "클래스 FileGdbOptions"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Formats.FileGdb.FileGdbOptions 클래스. FileGDB 형식에 대한 드라이버별 옵션"
type: docs
weight: 1860
url: /ko/net/aspose.gis.formats.filegdb/filegdboptions/
---
## FileGdbOptions class

FileGDB 형식에 대한 드라이버별 옵션입니다.

```csharp
public sealed class FileGdbOptions : DriverOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [FileGdbOptions](filegdboptions/)() | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 각 기하학에서 닫히지 않은 LinearRing을 닫을지 여부를 결정합니다. 기본값은 `false`입니다. |
| [CoordinatePrecisionGrid](../../aspose.gis.formats.filegdb/filegdboptions/coordinateprecisiongrid/) { get; set; } | 새 레이어에서 사용할 좌표 정밀도 그리드. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | 각 기하학 세그먼트의 중간에 새 점을 추가할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 각 기하학에서 근접 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)의 거리를 결정합니다. 기본값은 `0`입니다. |
| [EnsureValidCoordinatesRange](../../aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/) { get; set; } | 좌표가 유효 범위에 있어야 하는지 여부. |
| [ExpectedGeometryType](../../aspose.gis.formats.filegdb/filegdboptions/expectedgeometrytype/) { get; set; } | 레이어에 대한 예상 지오메트리 유형. 이 옵션을 설정하면 해당 유형의 지오메트리만 추가하도록 허용합니다. |
| [GeometryFieldName](../../aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/) { get; set; } | 지오메트리 필드의 이름. |
| [HasM](../../aspose.gis.formats.filegdb/filegdboptions/hasm/) { get; set; } | 레이어의 지오메트리가 'm' 좌표를 가질 수 있는지 여부. 기본값은 true입니다. |
| [HasZ](../../aspose.gis.formats.filegdb/filegdboptions/hasz/) { get; set; } | 레이어의 지오메트리가 'z' 좌표를 가질 수 있는지 여부. 기본값은 true입니다. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 곡선 기하학을 선형화하는 데 사용할 허용오차. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 M 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [MTolerance](../../aspose.gis.formats.filegdb/filegdboptions/mtolerance/) { get; set; } | M 스냅 허용 오차. |
| [ObjectIdFieldName](../../aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/) { get; set; } | 객체 ID 필드의 이름. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 각 기하학에서 동일한 세그먼트에 위치한 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)의 거리를 결정합니다. 기본값은 `0`입니다. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | 기하학이 레이어에 추가될 때 검증할지 여부를 결정합니다. `true`로 설정하면, 레이어에 추가될 때 각 기하학에 대해 [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 호출되고, 검증에 실패하면([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 `false`인 경우) [`GisException`](../../aspose.gis/gisexception/)이 발생합니다. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | 다각형 또는 멀티다각형을 라인스트링으로 변환하는 것이 허용되는지 여부를 결정합니다. 기본값은 `false`입니다. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 X 및 Y 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [XYTolerance](../../aspose.gis.formats.filegdb/filegdboptions/xytolerance/) { get; set; } | X 및 Y 스냅 허용 오차. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 Z 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [ZTolerance](../../aspose.gis.formats.filegdb/filegdboptions/ztolerance/) { get; set; } | Z 스냅 허용 오차. |

### 또 보기

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)



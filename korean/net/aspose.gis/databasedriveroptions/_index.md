---
title: "클래스 DatabaseDriverOptions"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.DatabaseDriverOptions 클래스. DatabaseDriver에 대한 옵션"
type: docs
weight: 1420
url: /ko/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

[`DatabaseDriver`](../databasedriver/)에 대한 옵션.

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 각 기하학에서 닫히지 않은 LinearRing을 닫을지 여부를 결정합니다. 기본값은 `false`입니다. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | 각 기하학 세그먼트의 중간에 새 점을 추가할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 각 기하학에서 근접 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../driveroptions/deletenearpoints/)에 대한 거리를 결정합니다. 기본값은 `0`입니다. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 곡선 기하학을 선형화하는 데 사용할 허용오차. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/)은 기하가 [`VectorLayer`](../vectorlayer/)에 추가될 때 또는 [`VectorLayer`](../vectorlayer/)에서 읽어올 때 M 좌표에 적용됩니다. 기본값은 [`Exact`](../precisionmodel/exact/)입니다. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 각 기하학에서 동일한 세그먼트에 위치한 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../driveroptions/simplifysegments/)에 대한 거리를 결정합니다. 기본값은 `0`입니다. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | 알 수 없는 기하 도형의 데이터베이스 SRS가 레이어에 추가될 때 어떻게 처리될지 결정합니다. 기본값은 ThrowException입니다. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | 기하가 레이어에 추가될 때 검증해야 하는지 여부를 결정합니다. `true`로 설정하면, 레이어에 추가될 때 각 기하에 대해 [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 호출되고, 검증이 실패하면([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 `false`인 경우) [`GisException`](../gisexception/)이 발생합니다. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | 다각형 또는 멀티다각형을 라인스트링으로 변환하는 것이 허용되는지 여부를 결정합니다. 기본값은 `false`입니다. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/)은 기하가 [`VectorLayer`](../vectorlayer/)에 추가될 때 또는 [`VectorLayer`](../vectorlayer/)에서 읽어올 때 X 및 Y 좌표에 적용됩니다. 기본값은 [`Exact`](../precisionmodel/exact/)입니다. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/)은 기하가 [`VectorLayer`](../vectorlayer/)에 추가될 때 또는 [`VectorLayer`](../vectorlayer/)에서 읽어올 때 Z 좌표에 적용됩니다. 기본값은 [`Exact`](../precisionmodel/exact/)입니다. |

### 또 보기

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



---
title: "클래스 GpxOptions"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Formats.Gpx.GpxOptions 클래스. GPX 형식에 대한 드라이버 전용 옵션"
type: docs
weight: 1980
url: /ko/net/aspose.gis.formats.gpx/gpxoptions/
---
## GpxOptions class

GPX 형식에 대한 드라이버별 옵션입니다.

```csharp
public class GpxOptions : DriverOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [GpxOptions](gpxoptions/)() | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 각 기하학에서 닫히지 않은 LinearRing을 닫을지 여부를 결정합니다. 기본값은 `false`입니다. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | 각 기하학 세그먼트의 중간에 새 점을 추가할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 각 기하학에서 근접 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)의 거리를 결정합니다. 기본값은 `0`입니다. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 곡선 기하학을 선형화하는 데 사용할 허용오차. |
| [MAttribute](../../aspose.gis.formats.gpx/gpxoptions/mattribute/) { get; set; } | 경로점, 라우트 포인트 및 트랙 포인트의 'M' 좌표로 내보낼 GPX 속성을 결정합니다. 동작은 [`ZAttribute`](./zattribute/)와 동일하며, 기본값은 `null`입니다. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 M 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [NestedAttributeSeparator](../../aspose.gis.formats.gpx/gpxoptions/nestedattributeseparator/) { get; } | 중첩된 속성 이름과 해당 인덱스를 구분하는 문자열입니다. 기본값은 두 개의 밑줄 "__"입니다. |
| [ReadNestedAttributes](../../aspose.gis.formats.gpx/gpxoptions/readnestedattributes/) { get; set; } | 'trkpt' 및 'rtept'와 같은 GPX 포인트에 내부 속성이 포함되는지 및 읽을지 여부를 결정합니다. 기본값은 `false`입니다. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 각 기하학에서 동일한 세그먼트에 위치한 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)의 거리를 결정합니다. 기본값은 `0`입니다. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | 기하학이 레이어에 추가될 때 검증할지 여부를 결정합니다. `true`로 설정하면, 레이어에 추가될 때 각 기하학에 대해 [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 호출되고, 검증에 실패하면([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 `false`인 경우) [`GisException`](../../aspose.gis/gisexception/)이 발생합니다. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | 다각형 또는 멀티다각형을 라인스트링으로 변환하는 것이 허용되는지 여부를 결정합니다. 기본값은 `false`입니다. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 X 및 Y 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [ZAttribute](../../aspose.gis.formats.gpx/gpxoptions/zattribute/) { get; set; } | 경로점, 라우트 포인트 및 트랙 포인트의 'Z' 좌표로 내보낼 GPX 속성을 결정합니다. `null`인 경우 'Z' 좌표로 내보낼 속성이 없습니다. 기본값은 "ele"입니다. 가능한 값은 double 형식으로 표현할 수 있는 모든 GPX XML 속성의 이름이며(예: "speed", "magvar", "geoidheight" 등). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 Z 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |

### 또 보기

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gpx](../../aspose.gis.formats.gpx/)
* assembly [Aspose.GIS](../../)



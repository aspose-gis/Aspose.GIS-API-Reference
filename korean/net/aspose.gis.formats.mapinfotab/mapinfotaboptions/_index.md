---
title: "클래스 MapInfoTabOptions"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Formats.MapInfoTab.MapInfoTabOptions 클래스. MapInfo Tab 형식에 대한 드라이버별 옵션입니다."
type: docs
weight: 2250
url: /ko/net/aspose.gis.formats.mapinfotab/mapinfotaboptions/
---
## MapInfoTabOptions class

MapInfo Tab 형식에 대한 드라이버별 옵션입니다.

```csharp
public class MapInfoTabOptions : DriverOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [MapInfoTabOptions](mapinfotaboptions/)() | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [BlockSize](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/blocksize/) { get; set; } | '*.map' 파일에 대한 블록 크기(512의 배수). 기본값은 16384이며, 유효한 값은 512에서 32256까지입니다. |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 각 기하학에서 닫히지 않은 LinearRing을 닫을지 여부를 결정합니다. 기본값은 `false`입니다. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | 각 기하학 세그먼트의 중간에 새 점을 추가할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 각 기하학에서 근접 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)의 거리를 결정합니다. 기본값은 `0`입니다. |
| [IsIgnoreWrongData](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/isignorewrongdata/) { get; set; } | 잘못된 데이터를 처리할 때 예외를 발생시킬지 아니면 기본값을 설정할지를 결정합니다. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 곡선 기하학을 선형화하는 데 사용할 허용오차. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 M 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 각 기하학에서 동일한 세그먼트에 위치한 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)의 거리를 결정합니다. 기본값은 `0`입니다. |
| [TextStringAttribute](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/textstringattribute/) { get; set; } | 'Text' 그래픽 객체의 텍스트를 나타내는 속성 이름을 지정합니다. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | 기하학이 레이어에 추가될 때 검증할지 여부를 결정합니다. `true`로 설정하면, 레이어에 추가될 때 각 기하학에 대해 [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 호출되고, 검증에 실패하면([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 `false`인 경우) [`GisException`](../../aspose.gis/gisexception/)이 발생합니다. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | 다각형 또는 멀티다각형을 라인스트링으로 변환하는 것이 허용되는지 여부를 결정합니다. 기본값은 `false`입니다. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 X 및 Y 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 Z 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |

### 또 보기

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../aspose.gis.formats.mapinfotab/)
* assembly [Aspose.GIS](../../)



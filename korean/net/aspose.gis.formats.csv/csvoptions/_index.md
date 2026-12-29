---
title: "클래스 CsvOptions"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Formats.Csv.CsvOptions 클래스. CSV 형식에 대한 드라이버별 옵션입니다."
type: docs
weight: 1700
url: /ko/net/aspose.gis.formats.csv/csvoptions/
---
## CsvOptions class

CSV 형식에 대한 드라이버별 옵션입니다.

```csharp
public class CsvOptions : DriverOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [CsvOptions](csvoptions/)() | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | 각 기하학에서 닫히지 않은 LinearRing을 닫을지 여부를 결정합니다. 기본값은 `false`입니다. |
| [ColumnM](../../aspose.gis.formats.csv/csvoptions/columnm/) { get; set; } | M 좌표 값을 포함하는 열의 이름을 가져오거나 설정합니다. 기본값은 `null`입니다. |
| [ColumnWkt](../../aspose.gis.formats.csv/csvoptions/columnwkt/) { get; set; } | 지오메트리를 나타내는 Well-Known Text를 포함하는 열의 이름을 가져오거나 설정합니다. 기본값은 `null`입니다. |
| [ColumnX](../../aspose.gis.formats.csv/csvoptions/columnx/) { get; set; } | X 좌표 값을 포함하는 열의 이름을 가져오거나 설정합니다. 기본값은 `null`입니다. |
| [ColumnY](../../aspose.gis.formats.csv/csvoptions/columny/) { get; set; } | Y 좌표 값을 포함하는 열의 이름을 가져오거나 설정합니다. 기본값은 `null`입니다. |
| [ColumnZ](../../aspose.gis.formats.csv/csvoptions/columnz/) { get; set; } | Z 좌표 값을 포함하는 열의 이름을 가져오거나 설정합니다. 기본값은 `null`입니다. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | 각 기하학 세그먼트의 중간에 새 점을 추가할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | 각 기하학에서 근접 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/)의 거리를 결정합니다. 기본값은 `0`입니다. |
| [Delimiter](../../aspose.gis.formats.csv/csvoptions/delimiter/) { get; set; } | 값을 구분하기 위해 구분자로 사용되는 문자를 가져오거나 설정합니다. 기본값은 ','입니다. |
| [DoubleQuoteEscape](../../aspose.gis.formats.csv/csvoptions/doublequoteescape/) { get; set; } | 큰따옴표를 이스케이프하기 위해 사용되는 문자를 가져오거나 설정합니다. 기본값은 '"'입니다. |
| [HasAttributeNames](../../aspose.gis.formats.csv/csvoptions/hasattributenames/) { get; set; } | 속성 이름이 포함된 헤더 행이 존재하는지 결정합니다. 기본값은 `true`입니다. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | 곡선 기하학을 선형화하는 데 사용할 허용오차. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 M 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | 각 기하학에서 동일한 세그먼트에 위치한 점을 삭제할지 여부를 결정합니다. 기본값은 `false`입니다. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/)의 거리를 결정합니다. 기본값은 `0`입니다. |
| [StartLineNumber](../../aspose.gis.formats.csv/csvoptions/startlinenumber/) { get; set; } | 데이터를 읽을 때 첫 번째가 될 행의 0 기반 번호를 가져오거나 설정합니다. 기본값은 0입니다. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | 기하학이 레이어에 추가될 때 검증할지 여부를 결정합니다. `true`로 설정하면, 레이어에 추가될 때 각 기하학에 대해 [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 호출되고, 검증에 실패하면([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/)이 `false`인 경우) [`GisException`](../../aspose.gis/gisexception/)이 발생합니다. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | 다각형 또는 멀티다각형을 라인스트링으로 변환하는 것이 허용되는지 여부를 결정합니다. 기본값은 `false`입니다. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 X 및 Y 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | 기하학이 [`VectorLayer`](../../aspose.gis/vectorlayer/)에 추가되거나 [`VectorLayer`](../../aspose.gis/vectorlayer/)에서 읽어올 때 Z 좌표에 적용되는 [`PrecisionModel`](../../aspose.gis/precisionmodel/)입니다. 기본값은 [`Exact`](../../aspose.gis/precisionmodel/exact/)입니다. |

### 또 보기

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Csv](../../aspose.gis.formats.csv/)
* assembly [Aspose.GIS](../../)



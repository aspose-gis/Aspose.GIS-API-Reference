---
title: "클래스 GeometryOperations"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.GeoTools.GeometryOperations 클래스. 이 기하 연산 클래스는 기하 객체를 위한 추가 지오프로세싱 알고리즘을 제공합니다."
type: docs
weight: 2490
url: /ko/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

Geometry operations 클래스는 기하학을 위한 추가 지리 처리 알고리즘을 제공합니다.

```csharp
public static class GeometryOperations
```

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | 포인트(사이트) 컬렉션에 대한 중심선 다이어그램을 구축합니다. |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | 폴리곤에 대한 중심선 다이어그램을 구축합니다. |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | 필요한 경우 링 내의 기하학적 세그먼트를 닫습니다. |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | 각 세그먼트의 중간에 새로운 포인트를 추가하여 중점을 생성합니다. |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | 너무 가깝게 위치한 포인트들을 삭제합니다. |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | 레이어에서 기하 컬렉션을 추출합니다. |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | 중심선 길이를 가져옵니다. |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | 중심선 길이를 가져옵니다. |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | 포인트(사이트) 컬렉션에 대한 "Voronoi" 다이어그램을 구축합니다. |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | 기하 컬렉션을 유형별로 정렬하여 네 개의 컬렉션(포인트, 라인, 폴리곤 및 기타 유형)으로 나눕니다. |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | 같은 세그먼트에 위치한 포인트들을 삭제합니다. |

## 비고

[`Geometry`](../../aspose.gis.geometries/geometry/) 메서드에서 찾을 수 있는 다른 알고리즘

### 또 보기

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)



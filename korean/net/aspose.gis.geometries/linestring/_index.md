---
title: "클래스 LineString"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Geometries.LineString 클래스. 다중 정점 라인"
type: docs
weight: 2900
url: /ko/net/aspose.gis.geometries/linestring/
---
## LineString class

다중 정점 라인입니다.

```csharp
public class LineString : Curve, ILineString
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [LineString](linestring/#constructor)() | 새 `LineString` 클래스 인스턴스를 초기화합니다. |
| [LineString](linestring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | 새 `LineString` 클래스 인스턴스를 초기화합니다. |
| [LineString](linestring/#constructor_1)(ILineString) | 새 `LineString` 클래스 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | 이 [`Geometry`](../geometry/)의 좌표 차원 수를 가져옵니다. |
| [Count](../../aspose.gis.geometries/linestring/count/) { get; } | `LineString`의 점 개수를 가져옵니다. |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | 이 [`Geometry`](../geometry/)의 위상 차원을 가져옵니다. |
| override [EndPoint](../../aspose.gis.geometries/linestring/endpoint/) { get; } | 곡선의 끝점 복사본을 반환합니다. |
| override [GeometryType](../../aspose.gis.geometries/linestring/geometrytype/) { get; } | 지오메트리의 유형을 가져옵니다. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | 이 지오메트리가 곡선(선형이 아닌) 지오메트리를 포함하고 있는지 여부를 나타내는 값을 가져옵니다. |
| [HasM](../../aspose.gis.geometries/linestring/hasm/) { get; set; } | 이 인스턴스에 M 좌표가 있는지 여부를 나타내는 값을 가져옵니다. |
| [HasZ](../../aspose.gis.geometries/linestring/hasz/) { get; set; } | 이 인스턴스에 Z 좌표가 있는지 여부를 나타내는 값을 가져옵니다. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | 곡선이 닫혔는지 여부를 나타내는 값을 가져옵니다. 곡선은 시작점이 끝점과 같으면 닫힌 것입니다. |
| override [IsEmpty](../../aspose.gis.geometries/linestring/isempty/) { get; } | 이 인스턴스가 비어 있는지 여부를 나타내는 값을 가져옵니다. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | SFA 관점에서 이 인스턴스가 단순한지 여부를 나타내는 값을 가져옵니다. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | 이 인스턴스가 유효한지 여부를 나타내는 값을 가져옵니다. |
| [Item](../../aspose.gis.geometries/linestring/item/) { get; set; } | 지정된 인덱스의 [`IPoint`](../ipoint/)을 가져오거나 설정합니다. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/linestring/spatialreferencesystem/) { get; set; } | 이 인스턴스의 SpatialReferenceSystem을 가져옵니다. 이 속성은 SpatialReferenceSystem이 설정되지 않은 경우 `null`일 수 있습니다. 새로운 SpatialReferenceSystem을 할당해도 좌표 변환은 수행되지 않으며, 참조만 변경됩니다. |
| override [StartPoint](../../aspose.gis.geometries/linestring/startpoint/) { get; } | 곡선의 시작점 복사본을 반환합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/#addpoint)(IPoint) | 라인 끝에 점을 추가합니다. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/#addpoint_1)(double, double) | 라인 끝에 점을 추가합니다. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/#addpoint_2)(double, double, double) | 라인 끝에 점을 추가합니다. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/#addpoint_3)(double, double, double, double) | 라인 끝에 점을 추가합니다. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | 이 지오메트리를 Well-Known Binary 표현으로 변환합니다. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | 이 지오메트리를 Well-Known Binary 표현으로 변환합니다. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | 이 지오메트리를 이미지 표현으로 내보냅니다. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | 이 지오메트리를 이미지 표현으로 내보냅니다. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | 이 지오메트리를 이미지 표현으로 내보냅니다. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | 이 지오메트리를 Well-Known Text 표현으로 변환합니다. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | 이 지오메트리를 Well-Known Text 표현으로 변환합니다. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | 이 지오메트리를 Well-Known Text 표현으로 변환합니다. |
| override [Clone](../../aspose.gis.geometries/linestring/clone/)() | 이 인스턴스를 복제합니다. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | 이 지오메트리가 지정된 지오메트리에 의해 포함되는지 여부를 판단합니다. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | 이 지오메트리가 지정된 지오메트리를 포함하는지 여부를 판단합니다. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | 이 지오메트리와 지정된 지오메트리가 교차하는지 여부를 판단합니다. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | 지정된 지오메트리를 이 지오메트리에서 빼냅니다. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | 이 지오메트리가 지정된 지오메트리와 분리되어 있는지 여부를 판단합니다. |
| [Equals](../../aspose.gis.geometries/linestring/equals/#equals)(ILineString) | 현재 객체가 동일한 유형의 다른 객체와 같은지 여부를 나타냅니다. |
| override [Equals](../../aspose.gis.geometries/linestring/equals/#equals_1)(object) | 지정된 객체가 현재 객체와 같은지 여부를 확인합니다. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | 이 지오메트리의 면적을 계산합니다. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | 이 지오메트리 주변에 버퍼 영역을 계산합니다. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | 이 지오메트리의 중심점을 계산합니다. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | 이 지오메트리의 볼록 껍질을 계산합니다. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | 이 지오메트리와 지정된 지오메트리 사이의 최소 거리를 계산합니다. |
| [GetEnumerator](../../aspose.gis.geometries/linestring/getenumerator/)() | 컬렉션을 순회하는 열거자를 반환합니다. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | 이 지오메트리의 경계 범위를 계산하고 반환합니다. |
| override [GetHashCode](../../aspose.gis.geometries/linestring/gethashcode/)() | 기본 해시 함수로 사용됩니다. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | 이 지오메트리의 길이를 계산합니다. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | 이 기하와 지정된 기하 사이의 교차점을 생성합니다. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | 이 기하가 지정된 범위와 교차하는지 여부를 결정합니다. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | 이 기하와 지정된 기하가 교차하는지 여부를 결정합니다. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | 이 기하가 지정된 기하와 겹치는지 여부를 결정합니다. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | 이 기하와 지정된 기하의 DE-9IM 교차 행렬이 제공된 패턴과 일치하는지 여부를 결정합니다. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | 이 기하의 선으로 표현된 폴리곤을 가져옵니다. |
| override [Reverse](../../aspose.gis.geometries/linestring/reverse/)() | 이 `LineString`의 점 순서를 반전시킵니다. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | M 좌표를 지정된 소수 자릿수로 반올림합니다. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | X 및 Y 좌표를 지정된 소수 자릿수로 반올림합니다. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Z 좌표를 지정된 소수 자릿수로 반올림합니다. |
| override [SetEmpty](../../aspose.gis.geometries/linestring/setempty/)() | 이 [`Geometry`](../geometry/)을 비웁니다. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | 이 기하가 지정된 기하를 공간적으로 포함하는지 여부를 결정합니다. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | 이 기하가 지정된 기하와 공간적으로 같은지 여부를 결정합니다. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | 이 기하와 지정된 기하 사이의 대칭 차이를 생성합니다. |
| [ToEditable](../../aspose.gis.geometries/linestring/toeditable/#toeditable_2)() | 이 기하학의 편집 가능한 복사본을 가져옵니다. (3가지 메서드) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | 이 기하의 편집 가능한 복사본을 가져옵니다. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | 기본 `tolerance`를 사용하여 이 기하의 근사 또는 동등한 비곡선 버전을 가져옵니다. (2개 메서드) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | 지정된 `tolerance`를 사용하여 이 기하의 근사 또는 동등한 비곡선 버전을 가져옵니다. (2개 메서드) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | 현재 객체를 나타내는 문자열을 반환합니다. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | 이 기하를 Svg 표현으로 변환합니다. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | 이 기하와 지정된 기하가 접하는지 여부를 결정합니다. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | 이 기하와 지정된 기하를 합칩니다. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | 이 기하가 지정된 범위 내에 있는지 여부를 결정합니다. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | 이 기하가 지정된 기하 내에 있는지 여부를 결정합니다. |
| [operator ==](../../aspose.gis.geometries/linestring/op_equality/) | 연산자 ==를 구현합니다. |
| [operator !=](../../aspose.gis.geometries/linestring/op_inequality/) | 연산자 !=를 구현합니다. |

### 또 보기

* class [Curve](../curve/)
* interface [ILineString](../ilinestring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



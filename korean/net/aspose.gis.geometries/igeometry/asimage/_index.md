---
title: "IGeometry.AsImage"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IGeometry 메서드. 이 지오메트리를 이미지 표현으로 내보냅니다"
type: docs
weight: 110
url: /ko/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

이 지오메트리를 이미지 표현으로 내보냅니다.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| outputPath | AbstractPath | 출력 이미지의 경로. |
| 너비 | 측정 | 지도 너비. |
| 높이 | 측정 | 지도 높이. |
| 렌더러 | 렌더러 | 사용할 렌더러. |
| 심볼라이저 | VectorSymbolizer | 렌더링에 사용할 심볼라이저입니다. `null`인 경우 기본 심볼라이저가 사용됩니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 모든 인수 `null`. |
| IOException | I/O 오류가 발생했습니다. |
| [GisException](../../../aspose.gis/gisexception/) | GIS 데이터를 처리하거나 읽는 중 오류가 발생했습니다. |
| ArgumentException | 너비 또는 높이의 단위는 !:SpatialReferencing.Unit.MapUnits입니다. |
| ArgumentOutOfRangeException | 너비 또는 높이가 음수이거나 0입니다. |

### 또 보기

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

이 지오메트리를 이미지 표현으로 내보냅니다.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| outputPath | String | 출력 이미지의 경로. |
| 너비 | 측정 | 지도 너비. |
| 높이 | 측정 | 지도 높이. |
| 렌더러 | 렌더러 | 사용할 렌더러. |
| 심볼라이저 | VectorSymbolizer | 렌더링에 사용할 심볼라이저입니다. `null`인 경우 기본 심볼라이저가 사용됩니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 모든 인수 `null`. |
| IOException | I/O 오류가 발생했습니다. |
| [GisException](../../../aspose.gis/gisexception/) | GIS 데이터를 처리하거나 읽는 중 오류가 발생했습니다. |
| ArgumentException | 너비 또는 높이의 단위는 !:SpatialReferencing.Unit.MapUnits입니다. |
| ArgumentOutOfRangeException | 너비 또는 높이가 음수이거나 0입니다. |

### 또 보기

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

이 지오메트리를 이미지 표현으로 내보냅니다.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 너비 | 측정 | 지도 너비. |
| 높이 | 측정 | 지도 높이. |
| 렌더러 | 렌더러 | 사용할 렌더러. |
| 심볼라이저 | VectorSymbolizer | 렌더링에 사용할 심볼라이저입니다. `null`인 경우 기본 심볼라이저가 사용됩니다. |

### 반환 값

스트림 형태의 이미지

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 모든 인수 `null`. |
| IOException | I/O 오류가 발생했습니다. |
| [GisException](../../../aspose.gis/gisexception/) | GIS 데이터를 처리하거나 읽는 중 오류가 발생했습니다. |
| ArgumentException | 너비 또는 높이의 단위는 !:SpatialReferencing.Unit.MapUnits입니다. |
| ArgumentOutOfRangeException | 너비 또는 높이가 음수이거나 0입니다. |

### 또 보기

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



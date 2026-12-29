---
title: "ShapefileDriver.EditLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "ShapefileDriver 메서드. 레이어를 편집하기 위해 엽니다"
type: docs
weight: 50
url: /ko/net/aspose.gis.formats.shapefile/shapefiledriver/editlayer/
---
## EditLayer(AbstractPath, DriverOptions) {#editlayer}

레이어를 편집을 위해 엽니다.

```csharp
public override VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

다음의 인스턴스 [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../../aspose.gis/gisexception/) | 파일에서 피처를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(string, ShapefileOptions) {#editlayer_3}

레이어를 편집을 위해 엽니다.

```csharp
public VectorLayer EditLayer(string path, ShapefileOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 옵션 | ShapefileOptions | 드라이버별 옵션. |

### 반환 값

다음의 인스턴스 [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, ShapefileOptions) {#editlayer_1}

레이어를 편집을 위해 엽니다.

```csharp
public VectorLayer EditLayer(AbstractPath path, ShapefileOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 옵션 | ShapefileOptions | 드라이버별 옵션. |

### 반환 값

다음의 인스턴스 [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)



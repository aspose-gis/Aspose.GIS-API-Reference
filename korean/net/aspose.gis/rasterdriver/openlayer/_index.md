---
title: "RasterDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "RasterDriver 메서드. 레이어를 읽기 위해 엽니다"
type: docs
weight: 20
url: /ko/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

읽기를 위해 레이어를 엽니다.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 옵션 | RasterDriverOptions | 드라이버별 옵션. |

### 반환 값

다음 인스턴스: [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 래스터 레이어를 열 수 없습니다 ([`CanOpenLayers`](../canopenlayers/) 참조). |

### 또 보기

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

읽기를 위해 레이어를 엽니다.

```csharp
public RasterLayer OpenLayer(string path)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |

### 반환 값

다음 인스턴스: [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 래스터 레이어를 열 수 없습니다 ([`CanOpenLayers`](../canopenlayers/) 참조). |

### 또 보기

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

읽기를 위해 레이어를 엽니다.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |

### 반환 값

다음 인스턴스: [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 래스터 레이어를 열 수 없습니다 ([`CanOpenLayers`](../canopenlayers/) 참조). |

### 또 보기

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

읽기를 위해 레이어를 엽니다.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 옵션 | RasterDriverOptions | 드라이버별 옵션. |

### 반환 값

다음 인스턴스: [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 래스터 레이어를 열 수 없습니다 ([`CanOpenLayers`](../canopenlayers/) 참조). |

### 또 보기

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)



---
title: "FileDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileDriver 메서드. 레이어를 읽기 위해 엽니다."
type: docs
weight: 90
url: /ko/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

읽기를 위해 레이어를 엽니다.

```csharp
public VectorLayer OpenLayer(string path)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서 피처를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 벡터 레이어를 열 수 없습니다 ([`CanOpenLayers`](../canopenlayers/)를 참조하십시오). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

읽기를 위해 레이어를 엽니다.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서 피처를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 벡터 레이어를 열 수 없습니다 ([`CanOpenLayers`](../canopenlayers/)를 참조하십시오). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

읽기를 위해 레이어를 엽니다.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서 피처를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 벡터 레이어를 열 수 없습니다 ([`CanOpenLayers`](../canopenlayers/)를 참조하십시오). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

읽기를 위해 레이어를 엽니다.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서 피처를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 벡터 레이어를 열 수 없습니다 ([`CanOpenLayers`](../canopenlayers/)를 참조하십시오). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



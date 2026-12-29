---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileDriver 메서드. 레이어를 생성하고 추가를 위해 엽니다."
type: docs
weight: 60
url: /ko/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public VectorLayer CreateLayer(string path)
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
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 벡터 레이어를 생성할 수 없습니다 ([`CanCreateLayers`](../cancreatelayers/) 참조). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 벡터 레이어를 생성할 수 없습니다 ([`CanCreateLayers`](../cancreatelayers/) 참조). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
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
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 벡터 레이어를 생성할 수 없습니다 ([`CanCreateLayers`](../cancreatelayers/) 참조). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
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
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버가 벡터 레이어를 생성할 수 없습니다 ([`CanCreateLayers`](../cancreatelayers/) 참조). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 공간 참조 시스템이 드라이버에서 지원되지 않습니다. 지원 여부를 확인하려면 [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/)를 사용하십시오. |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 공간 참조 시스템이 드라이버에서 지원되지 않습니다. 지원 여부를 확인하려면 [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/)를 사용하십시오. |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 공간 참조 시스템이 드라이버에서 지원되지 않습니다. 지원 여부를 확인하려면 [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/)를 사용하십시오. |
| NotSupportedException | 드라이버가 벡터 레이어를 생성할 수 없습니다 ([`CanCreateLayers`](../cancreatelayers/) 참조). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

[`VectorLayer`](../../vectorlayer/) 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 공간 참조 시스템이 드라이버에서 지원되지 않습니다. 지원 여부를 확인하려면 [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/)를 사용하십시오. |
| NotSupportedException | 드라이버가 벡터 레이어를 생성할 수 없습니다 ([`CanCreateLayers`](../cancreatelayers/) 참조). |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



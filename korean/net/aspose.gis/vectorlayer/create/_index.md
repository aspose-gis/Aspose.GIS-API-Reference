---
title: "VectorLayer.Create"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 메서드. 레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다."
type: docs
weight: 10
url: /ko/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |

### 반환 값

쓰기 전용 레이어.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

쓰기 전용 레이어.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |

### 반환 값

쓰기 전용 레이어.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

레이어를 생성하고 새 피처를 추가할 수 있도록 엽니다.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |
| 옵션 | DriverOptions | 드라이버별 옵션. |

### 반환 값

쓰기 전용 레이어.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에 피처를 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

[`VectorLayer`](../)의 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버에서 공간 참조 시스템을 지원하지 않습니다. 공간 참조 시스템이 지원되는지 확인하려면 [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/)를 사용하십시오. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

[`VectorLayer`](../)의 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버에서 공간 참조 시스템을 지원하지 않습니다. 공간 참조 시스템이 지원되는지 확인하려면 [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/)를 사용하십시오. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |
| 옵션 | DriverOptions | 드라이버별 옵션. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

[`VectorLayer`](../)의 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버에서 공간 참조 시스템을 지원하지 않습니다. 공간 참조 시스템이 지원되는지 확인하려면 [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/)를 사용하십시오. |

### 또 보기

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

레이어를 생성하고 추가를 위해 엽니다.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 드라이버 | FileDriver | 사용할 드라이버. |
| 옵션 | DriverOptions | 드라이버별 옵션. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

[`VectorLayer`](../)의 인스턴스.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 경로가 `null`입니다. |
| ArgumentException | 옵션 객체가 이 드라이버에 대해 잘못된 유형을 가지고 있습니다. |
| [GisException](../../gisexception/) | 파일에서/파일로 피처를 읽거나 쓰는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |
| NotSupportedException | 드라이버에서 공간 참조 시스템을 지원하지 않습니다. 공간 참조 시스템이 지원되는지 확인하려면 [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/)를 사용하십시오. |

### 또 보기

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



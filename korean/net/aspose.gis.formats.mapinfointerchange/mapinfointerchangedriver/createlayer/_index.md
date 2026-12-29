---
title: "MapInfoInterchangeDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "MapInfoInterchangeDriver 메서드. 레이어를 생성하고 새 피처를 추가하기 위해 엽니다"
type: docs
weight: 40
url: /ko/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangedriver/createlayer/
---
## CreateLayer(string, MapInfoInterchangeOptions) {#createlayer_7}

레이어를 생성하고 새로운 피처를 추가하기 위해 엽니다.

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 옵션 | MapInfoInterchangeOptions | 드라이버별 옵션. |

### 반환 값

다음의 인스턴스 [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 레이어가 이미 존재합니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

레이어를 생성하고 새로운 피처를 추가하기 위해 엽니다.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | AbstractPath | 파일에 대한 경로. |
| 옵션 | DriverOptions | 드라이버별 옵션. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

다음의 인스턴스 [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 레이어가 이미 존재합니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, MapInfoInterchangeOptions, SpatialReferenceSystem) {#createlayer_8}

레이어를 생성하고 새로운 피처를 추가하기 위해 엽니다.

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 경로 | String | 파일에 대한 경로. |
| 옵션 | MapInfoInterchangeOptions | 드라이버별 옵션. |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

다음의 인스턴스 [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 레이어가 이미 존재합니다. |
| NotSupportedException | 드라이버가 공간 참조 시스템을 지원하지 않습니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)



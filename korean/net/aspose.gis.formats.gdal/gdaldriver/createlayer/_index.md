---
title: "GdalDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GdalDriver 메서드. 레이어를 생성하고 새로운 피처를 추가하기 위해 엽니다"
type: docs
weight: 40
url: /ko/net/aspose.gis.formats.gdal/gdaldriver/createlayer/
---
## GdalDriver.CreateLayer method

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
| NotSupportedException | 드라이버가 공간 참조 시스템을 지원하지 않습니다. |

### 또 보기

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GdalDriver](../)
* namespace [Aspose.Gis.Formats.GDAL](../../gdaldriver/)
* assembly [Aspose.GIS](../../../)



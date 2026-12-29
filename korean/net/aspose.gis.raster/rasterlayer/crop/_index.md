---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "RasterLayer 메서드. 형태와 밴드 마스크를 사용하여 래스터 레이어를 잘라냅니다."
type: docs
weight: 110
url: /ko/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

형태 폼(및 밴드 마스크)을 사용하여 래스터 레이어를 자릅니다.

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 지오메트리 | IGeometry | Geometry는 형태를 나타냅니다. |
| 마스크들 | Double[] | 잘라내기 레이어용 마스크 |

### 반환 값

잘린 래스터 레이어입니다. 교차점이 없을 경우 `null`을 반환합니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 null일 수 없습니다. 매개변수 이름: geometry. |
| NotSupportedException | 인수는 polygon 또는 surface와 달라서는 안 됩니다. 매개변수 이름: geometry. |
| InvalidOperationException | 원본 레이어는 다른 CropRasterLayer가 될 수 없습니다. |
| [GisException](../../../aspose.gis/gisexception/) | 레이어를 자르는 중 오류가 발생했습니다. |

### 또 보기

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

밴드 마스크를 사용하여 래스터 레이어를 자릅니다)

```csharp
public RasterLayer Crop(double[] masks)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 마스크들 | Double[] | 잘라내기 레이어용 마스크 |

### 반환 값

잘린 래스터 레이어입니다. 교차점이 없을 경우 `null`을 반환합니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException |  |

### 또 보기

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)



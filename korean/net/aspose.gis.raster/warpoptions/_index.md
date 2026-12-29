---
title: "클래스 WarpOptions"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Raster.WarpOptions 클래스. 래스터 워핑 옵션입니다."
type: docs
weight: 3870
url: /ko/net/aspose.gis.raster/warpoptions/
---
## WarpOptions class

래스터 워핑 옵션.

```csharp
public class WarpOptions
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [WarpOptions](warpoptions/)() | 기본 생성자. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [CellHeight](../../aspose.gis.raster/warpoptions/cellheight/) { get; set; } | 래스터 셀의 새로운 높이(대상 지리참조 단위)를 지정합니다. 값이 0으로 설정되면 [`CellHeight`](./cellheight/)가 자동으로 계산됩니다. 기본값은 "0"입니다. |
| [CellWidth](../../aspose.gis.raster/warpoptions/cellwidth/) { get; set; } | 래스터 셀의 새로운 너비(대상 지리참조 단위)를 지정합니다. 값이 0으로 설정되면 [`CellWidth`](./cellwidth/)가 자동으로 계산됩니다. 기본값은 "0"입니다. |
| [DefaultSpatialReferenceSystem](../../aspose.gis.raster/warpoptions/defaultspatialreferencesystem/) { get; set; } | 소스 공간 참조가 없을 경우 값을 지정합니다. |
| [Height](../../aspose.gis.raster/warpoptions/height/) { get; set; } | 출력 래스터 높이를 픽셀 및 열 단위로 지정합니다. 값이 0으로 설정되면 높이가 자동으로 계산됩니다. 기본값은 "0"입니다. |
| [TargetExtent](../../aspose.gis.raster/warpoptions/targetextent/) { get; set; } | 래스터 레이어를 왜곡하기 위한 경계를 지정합니다. `null` 로 설정하면, 왜곡 중에 래스터의 모든 셀을 포함하도록 범위가 계산됩니다. |
| [TargetSpatialReferenceSystem](../../aspose.gis.raster/warpoptions/targetspatialreferencesystem/) { get; set; } | 대상 공간 참조를 지정합니다. `null` 로 설정하면 기본 또는 원본 공간 참조가 사용됩니다. |
| [Width](../../aspose.gis.raster/warpoptions/width/) { get; set; } | 출력 래스터의 너비(픽셀 및 열)를 지정합니다. 값이 0으로 설정되면 너비가 자동으로 계산됩니다. 기본값은 "0"입니다. |

### 또 보기

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)



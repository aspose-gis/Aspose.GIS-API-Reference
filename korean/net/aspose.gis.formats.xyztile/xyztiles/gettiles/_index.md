---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "XyzTiles 메서드. 공간 경계 상자와 줌 레벨에 따라 타일을 로드합니다."
type: docs
weight: 40
url: /ko/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

공간 경계 상자와 줌 레벨에 따라 타일을 로드합니다.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 줌 | Int32 | 타일을 로드하기 위한 줌 레벨입니다. 가장 높은 줌 레벨은 0이며, 대부분의 타일 제공자는 최대 약 22개의 줌 레벨을 가집니다. |
| extent | Extent | 타일을 로드하기 위한 경계 상자입니다. 누락된 경우 Wgs84 공간 참조가 사용됩니다. |

### 반환 값

웹 타일들.

### 또 보기

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)



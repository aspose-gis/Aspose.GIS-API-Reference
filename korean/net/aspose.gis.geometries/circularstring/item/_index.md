---
title: "CircularString.Item"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "CircularString 속성. 지정된 인덱스에서 IPoint를 가져오거나 설정합니다"
type: docs
weight: 90
url: /ko/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

지정된 인덱스에 있는 [`IPoint`](../../ipoint/)를 가져오거나 설정합니다.

```csharp
public IPoint this[int index] { get; set; }
```

| 매개변수 | 설명 |
| --- | --- |
| 인덱스 | 인덱스입니다. |

### Property Value

해당 [`IPoint`](../../ipoint/).

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | 인덱스가 범위를 벗어났습니다. |
| ArgumentNullException | 값이 `null`입니다. |
| ArgumentException | 포인트가 비어 있습니다. |
| ArgumentException | `[SpatialReferenceSystem](../../igeometry/spatialreferencesystem/)`와 인수의 [SpatialReferenceSystem](../spatialreferencesystem/)은 모두 `null`이 아니며 서로 같지 않습니다. |

### 또 보기

* interface [IPoint](../../ipoint/)
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)



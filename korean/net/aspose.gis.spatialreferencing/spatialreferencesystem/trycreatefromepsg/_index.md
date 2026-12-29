---
title: "SpatialReferenceSystem.TryCreateFromEpsg"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 메서드. 지정된 EPSG 코드를 기반으로 공간 참조 시스템을 생성합니다."
type: docs
weight: 400
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/
---
## SpatialReferenceSystem.TryCreateFromEpsg method

지정된 EPSG 코드를 기반으로 공간 참조 시스템을 생성합니다.

```csharp
public static bool TryCreateFromEpsg(int epsg, out SpatialReferenceSystem value)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| epsg | Int32 | 공간 참조 시스템의 EPSG 코드. |
| 값 | SpatialReferenceSystem& | 이 메서드가 `true`를 반환하면 지정된 EPSG 코드가 있는 SRS를 포함합니다; 그렇지 않으면 `null`을 포함합니다. |

### 반환 값

`true`는 지정된 EPSG 코드가 알려져 있고 SRS가 생성된 경우이며, `false`는 그 외의 경우입니다.

### 또 보기

* method [CreateFromEpsg](../createfromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



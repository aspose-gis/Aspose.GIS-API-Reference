---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 속성. 이 SRS가 두 개의 SRS의 결합인 복합인지 여부를 반환합니다. 복합 SRS에서 다음과 같은 SRS 조합이 유효한 것으로 간주됩니다. Geographic SRS + Vertical SRS인 경우 복합 SRS의 유형은 Geographic이 됩니다. Projected SRS + Vertical SRS인 경우 복합 SRS의 유형은 Projected가 됩니다. SRS 조합이 다르면 복합 SRS의 유형은 Unknown이 됩니다."
type: docs
weight: 130
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

이 SRS가 복합인지 여부를 반환합니다(두 개의 SRS가 결합된 경우). 복합 SRS에서 유효한 SRS 조합은 다음과 같습니다: Geographic SRS + Vertical SRS인 경우 복합 SRS의 유형은 Geographic이 됩니다. Projected SRS + Vertical SRS인 경우 복합 SRS의 유형은 Projected가 됩니다. 조합이 다르면 복합 SRS의 유형은 Unknown이 됩니다.

```csharp
public virtual bool IsCompound { get; }
```

## 비고

WKT에서는 이것이 COMPD_CS 입니다.

### 또 보기

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



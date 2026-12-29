---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 메서드. 이 SRS가 유효한지 판단합니다."
type: docs
weight: 240
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

이 SRS가 유효한지 확인합니다.

```csharp
public abstract bool Validate(out string errorMessage)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| errorMessage | String& | 메서드가 `false`를 반환하면, 이는 무효성에 대한 설명입니다. |

### 반환 값

SRS가 유효하면 `true`, 그렇지 않으면 `false`.

## 비고

유효한 SRS는 유효한 타원체를 가져야 합니다. - Geographic SRS는 정확히 하나의 동/서 축, 정확히 하나의 남/북 축, 그리고 선택적 상/하 축을 가져야 합니다(선택적 축은 Geographic SRS가 2D Geographic SRS와 수직 SRS의 복합일 때 존재합니다). - Projected SRS는 정확히 하나의 동/서 축, 정확히 하나의 남/북 축, 그리고 선택적 상/하 축을 가져야 합니다(선택적 축은 Projected SRS가 2D Geographic SRS와 수직 SRS의 복합일 때 존재합니다). - Geocentric SRS는 정확히 하나의 동/서 축, 정확히 하나의 남/북 축 및 정확히 하나의 기타 축을 가져야 합니다. - Vertical SRS는 정확히 하나의 상/하 축을 가져야 합니다. - Local SRS는 최소 하나의 축을 가져야 합니다. 축 방향은 미터가 아닙니다. - Compound SRS는 유효한 Geographic/Projected와 유효한 Vertical SRS의 조합이어야 합니다.

### 또 보기

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



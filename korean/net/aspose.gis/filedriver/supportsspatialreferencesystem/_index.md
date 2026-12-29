---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FileDriver 메서드. 지정된 공간 기준 시스템이 드라이버에서 지원되는지 여부를 결정합니다"
type: docs
weight: 100
url: /ko/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

지정된 공간 참조 시스템이 드라이버에서 지원되는지 여부를 결정합니다.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

불리언 값으로, 지정된 공간 기준 시스템이 드라이버에서 지원되는지 여부를 나타냅니다. `null`은 모든 드라이버에서 지원되는 것으로 간주됩니다.

## 비고

공간 기준 시스템이 지원되지 않으며 이를 [`CreateLayer`](../createlayer/) 메서드에 전달하면 NotSupportedException이 발생합니다.

### 또 보기

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



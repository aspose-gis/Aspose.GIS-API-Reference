---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "TopoJsonDriver 메서드. 지정된 공간 참조 시스템이 드라이버에서 지원되는지 여부를 판단합니다"
type: docs
weight: 60
url: /ko/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

지정된 공간 참조 시스템이 드라이버에서 지원되는지 여부를 결정합니다.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | 공간 참조 시스템. |

### 반환 값

불리언 값으로, 지정된 공간 참조 시스템이 드라이버에 의해 지원되는지 여부를 나타냅니다.

## 비고

TopoJSON의 경우, 지원되는 유일한 공간 참조 시스템은 'null'이며, 이는 TopoJSON 파일에 공간 참조 시스템 정보를 저장할 방법이 없고 TopoJSON 사양이 파일 내 기하학의 공간 참조 시스템을 지정하지 않기 때문입니다.

### 또 보기

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)



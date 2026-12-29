---
title: "DriverOptions.ValidateGeometriesOnWrite"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "DriverOptions 속성. 기하가 레이어에 추가될 때 검증해야 하는지 여부를 결정합니다. true로 설정하면 기하가 레이어에 추가될 때마다 IsValid가 호출되고, 검증에 실패하면 IsValid가 false가 되며 GisException이 발생합니다."
type: docs
weight: 90
url: /ko/net/aspose.gis/driveroptions/validategeometriesonwrite/
---
## DriverOptions.ValidateGeometriesOnWrite property

기하가 레이어에 추가될 때 검증해야 하는지 여부를 결정합니다. `true`로 설정하면, 각 기하가 레이어에 추가될 때 [`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/)이 호출되고, 검증에 실패하면 ([`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/)이 `false`인 경우) [`GisException`](../../gisexception/)이 발생합니다.

```csharp
public bool ValidateGeometriesOnWrite { get; set; }
```

## 비고

이는 생성 옵션이며 - 열기에 영향을 주지 않습니다.

### 또 보기

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)



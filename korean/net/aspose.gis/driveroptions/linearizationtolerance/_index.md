---
title: "DriverOptions.LinearizationTolerance"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "DriverOptions 속성. 곡선 기하를 선형화하는 데 사용할 허용 오차입니다."
type: docs
weight: 50
url: /ko/net/aspose.gis/driveroptions/linearizationtolerance/
---
## DriverOptions.LinearizationTolerance property

곡선 기하학을 선형화하는 데 사용할 허용오차.

```csharp
public double LinearizationTolerance { get; set; }
```

### Property Value

기하를 추가하기 전에 [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/)에 전달할 허용 오차입니다.

## 비고

이는 생성 옵션이며 - 열기에 영향을 주지 않습니다. 드라이버가 비선형 기하를 지원하지 않으면 자동으로 선형화됩니다. 이 속성은 선형화에 사용되는 [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) 메서드에 대한 인수를 지정합니다.

### 또 보기

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)



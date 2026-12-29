---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "MarkerCluster 속성. 클러스터 중심을 렌더링하기 전에 이 심볼라이저를 구성하는 데 사용되는 콜백입니다."
type: docs
weight: 20
url: /ko/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

클러스터 중심을 렌더링하기 전에 이 심볼라이저를 구성하는 데 사용되는 콜백입니다.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## 비고

이 콜백은 각 클러스터 중심을 렌더링하기 전에 호출됩니다. 렌더링될 피처와 이 심볼라이저의 복제본을 받아들입니다. 복제본의 속성을 변경함으로써 피처 속성에 따라 심볼라이저의 동작을 업데이트할 수 있습니다.

### 또 보기

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)



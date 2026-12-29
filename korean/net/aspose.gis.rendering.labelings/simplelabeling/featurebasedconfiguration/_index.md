---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SimpleLabeling 속성. 피처를 처리하기 전에 이 라벨링을 구성하는 데 사용되는 콜백"
type: docs
weight: 20
url: /ko/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

피처를 처리하기 전에 이 레이블링을 구성하는 데 사용되는 콜백입니다.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## 비고

이 콜백은 모든 피처에 레이블을 지정하기 전에 호출됩니다. 레이블이 지정될 피처와 해당 레이블링의 복제본을 받아들입니다. 복제본의 속성을 변경함으로써 피처의 속성에 따라 레이블링 동작을 업데이트할 수 있습니다.

### 또 보기

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)



---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SimpleLabeling プロパティ。フィーチャーを処理する前にこのラベリングを構成するために使用されるコールバック"
type: docs
weight: 20
url: /ja/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

フィーチャを処理する前にこのラベリングを構成するために使用されるコールバックです。

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## 備考

このコールバックは、すべてのフィーチャにラベル付けを行う前に呼び出されます。ラベル付けされようとしているフィーチャと、このラベル付けのクローンを受け取ります。クローンのプロパティを変更することで、フィーチャの属性に基づいてラベル付けの動作を更新できます。

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)



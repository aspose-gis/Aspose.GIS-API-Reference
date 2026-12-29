---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "MarkerCluster プロパティ。クラスターセンターをレンダリングする前にこのシンボライザーを構成するために使用されるコールバックです。"
type: docs
weight: 20
url: /ja/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

クラスタ中心をレンダリングする前にこのシンボライザーを構成するために使用されるコールバックです。

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## 備考

このコールバックは各クラスターセンターをレンダリングする前に呼び出されます。レンダリングされる直前のフィーチャーとこのシンボライザーのクローンを受け取ります。クローンのプロパティを変更することで、フィーチャーの属性に基づいてシンボライザーの動作を更新することが可能です。

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)



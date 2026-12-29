---
title: "RasterImageMarker.FeatureBasedConfiguration"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RasterImageMarker プロパティ。機能を描画する前にこのシンボライザーを構成するために使用されるコールバックです。"
type: docs
weight: 20
url: /ja/net/aspose.gis.rendering.symbolizers/rasterimagemarker/featurebasedconfiguration/
---
## RasterImageMarker.FeatureBasedConfiguration property

機能をレンダリングする前にこのシンボライザーを構成するために使用されるコールバック。

```csharp
public Action<Feature, RasterImageMarker> FeatureBasedConfiguration { get; set; }
```

## 備考

このコールバックは各フィーチャの描画前に呼び出されます。描画されようとしているフィーチャとこのシンボライザのクローンを受け取ります。クローンのプロパティを変更することで、フィーチャの属性に基づいてシンボライザの動作を更新できます。

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* class [RasterImageMarker](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rasterimagemarker/)
* assembly [Aspose.GIS](../../../)



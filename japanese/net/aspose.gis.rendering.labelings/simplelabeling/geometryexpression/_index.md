---
title: "SimpleLabeling.GeometryExpression"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SimpleLabeling プロパティ。ラベル付け用に変更されたジオメトリでフィーチャジオメトリを置き換える方法を提供します。このコールバックは FeatureBasedConfiguration の直後に最初に呼び出されます。デフォルトは null で、フィーチャジオメトリをそのまま使用します。"
type: docs
weight: 70
url: /ja/net/aspose.gis.rendering.labelings/simplelabeling/geometryexpression/
---
## SimpleLabeling.GeometryExpression property

ラベル付け用に変更されたジオメトリでフィーチャジオメトリを置き換える方法を提供します。このコールバックは [`FeatureBasedConfiguration`](../featurebasedconfiguration/) の直後に最初に呼び出されます。デフォルトは `null`（フィーチャジオメトリをそのまま使用）。

```csharp
public Func<Feature, IGeometry> GeometryExpression { get; set; }
```

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)



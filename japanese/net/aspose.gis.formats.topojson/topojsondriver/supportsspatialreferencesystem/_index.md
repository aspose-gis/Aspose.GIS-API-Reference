---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "TopoJsonDriver メソッド。指定された空間参照系がドライバーでサポートされているかどうかを判定します"
type: docs
weight: 60
url: /ja/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

指定された空間参照系がドライバでサポートされているかどうかを判定します。

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

ブール値。指定された空間参照系がドライバーでサポートされているかどうかを示します。

## 備考

TopoJSON では、サポートされている唯一の空間参照系は 'null' です。これは、TopoJSON ファイルに空間参照系情報を保存する方法がなく、TopoJSON 仕様でもファイル内のジオメトリの空間参照系が何であるかが指定されていないためです。

### 関連項目

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)



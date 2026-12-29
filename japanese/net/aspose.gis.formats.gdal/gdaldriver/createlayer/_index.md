---
title: "GdalDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GdalDriver メソッド。レイヤーを作成し、新しいフィーチャを追加できるように開きます"
type: docs
weight: 40
url: /ja/net/aspose.gis.formats.gdal/gdaldriver/createlayer/
---
## GdalDriver.CreateLayer method

レイヤーを作成し、新しいフィーチャの追加用に開きます。

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../../aspose.gis/vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーはすでに存在します。 |
| NotSupportedException | ドライバーは空間参照系をサポートしていません。 |

### 関連項目

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GdalDriver](../)
* namespace [Aspose.Gis.Formats.GDAL](../../gdaldriver/)
* assembly [Aspose.GIS](../../../)



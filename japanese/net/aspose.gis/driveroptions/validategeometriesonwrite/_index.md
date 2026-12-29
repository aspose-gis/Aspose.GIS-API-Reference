---
title: "DriverOptions.ValidateGeometriesOnWrite"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "DriverOptions プロパティ。ジオメトリがレイヤーに追加される際に検証すべきかどうかを決定します。true に設定すると、ジオメトリがレイヤーに追加されるたびに IsValid が呼び出され、検証に失敗した場合は IsValid が false となり GisException がスローされます。"
type: docs
weight: 90
url: /ja/net/aspose.gis/driveroptions/validategeometriesonwrite/
---
## DriverOptions.ValidateGeometriesOnWrite property

ジオメトリがレイヤーに追加される際に検証すべきかどうかを決定します。`true` に設定すると、ジオメトリがレイヤーに追加されるたびに [`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) が呼び出され、検証に失敗した場合（[`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) が `false`）、[`GisException`](../../gisexception/) がスローされます。

```csharp
public bool ValidateGeometriesOnWrite { get; set; }
```

## 備考

これは作成オプションです - 開くことには影響しません。

### 関連項目

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)



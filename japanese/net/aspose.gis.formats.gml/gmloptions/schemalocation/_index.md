---
title: "GmlOptions.SchemaLocation"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GmlOptions プロパティ。スペースで区切られた URI ペアのリストです。各ペアの最初の URI は名前空間の URI、2 番目の URI はその名前空間の XML スキーマへのパスです。null に設定すると、GmlDriver はドキュメントのルート要素から schemaLocation を読み取ろうとします。デフォルトは null です。"
type: docs
weight: 50
url: /ja/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

スペースで区切られた URI ペアのリストです。各ペアの最初の URI は名前空間の URI、2 番目の URI はその名前空間の XML スキーマへのパスです。`null` に設定すると、[`GmlDriver`](../../gmldriver/) はドキュメントのルート要素から schemaLocation を読み取ろうとします。デフォルトは `null` です。

```csharp
public string SchemaLocation { get; set; }
```

## 備考

Aspose.GIS は GML ファイルの XML スキーマを使用して [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/) を作成します。デフォルトでは、スキーマの場所は schemaLocation 属性から取得されます。この属性が存在しないか無効な場所を指している場合、Aspose.GIS は GML ファイルの読み取りに失敗します。このような場合はこのオプションを設定し、Aspose.GIS がスキーマをロードできるようにしてください。

## 例

"http://site.com/namespace http://site.com/schema.xsd"

### 関連項目

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



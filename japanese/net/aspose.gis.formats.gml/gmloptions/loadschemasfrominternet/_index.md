---
title: "GmlOptions.LoadSchemasFromInternet"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GmlOptions プロパティ。Aspose.GIS がインターネットから XML スキーマをロードできるかどうかを決定します。false に設定すると、file// で始まらない絶対 URI を持つスキーマはロードされません。デフォルトは false です。"
type: docs
weight: 20
url: /ja/net/aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/
---
## GmlOptions.LoadSchemasFromInternet property

Aspose.GIS がインターネットから XML スキーマをロードできるかどうかを決定します。`false` に設定すると、'file://' で始まらない絶対 URI のスキーマはロードされません。デフォルトは `false` です。

```csharp
public bool LoadSchemasFromInternet { get; set; }
```

## 備考

Aspose.GIS は GML ファイルの XML スキーマを使用して [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/) を作成します。XML スキーマファイルは GML ファイルと一緒に配布されるか、インターネット上に配置されることがあります。前者の場合、このオプションを `true` に設定して Aspose.GIS が XML スキーマをロードできるようにする必要があります。

### 関連項目

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



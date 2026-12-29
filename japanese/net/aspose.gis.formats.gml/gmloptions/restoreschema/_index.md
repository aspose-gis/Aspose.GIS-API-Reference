---
title: "GmlOptions.RestoreSchema"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GmlOptions プロパティ。XML スキーマが存在しない、またはロードできない GML ファイルの属性を Aspose.GIS が解析できるかどうかを決定します。true に設定すると、Aspose.GIS リーダーは XML スキーマの存在を必要としません。デフォルトは false です。"
type: docs
weight: 40
url: /ja/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

XML スキーマが欠落しているかロードできない Gml ファイルの属性を Aspose.GIS が解析できるかどうかを決定します。`true` に設定すると、Aspose.GIS リーダーは XML スキーマの存在を必要としません。デフォルトは `false` です。

```csharp
public bool RestoreSchema { get; set; }
```

## 備考

ドライバはファイルをスキャンし、“既知” のオブジェクトを探して組織構造を判断することで、フィーチャクラスとそれに関連するプロパティを自動的に解析しようとします。このアプローチはエラーが発生しやすいものの、関連する XML スキーマが失われた場合やインターネットからロードできない場合でも GML ファイルで動作するという利点があります。

### 関連項目

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



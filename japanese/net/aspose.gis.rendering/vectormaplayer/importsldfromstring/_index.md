---
title: "VectorMapLayer.ImportSldFromString"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorMapLayer メソッド。指定された Styled Layer Descriptor 文字列からスタイルをインポートします。"
type: docs
weight: 70
url: /ja/net/aspose.gis.rendering/vectormaplayer/importsldfromstring/
---
## VectorMapLayer.ImportSldFromString method

指定された Styled Layer Descriptor 文字列からスタイルをインポートします。

```csharp
public void ImportSldFromString(string sld, SldImportOptions options = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sld | String | Styled Layer Descriptor。 |
| オプション | SldImportOptions | インポートオプションです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| XmlException | XML の解析中にエラーが発生しました。 |
| FormatException | XML 内に SLD スタイルが見つかりませんでした。 |

## 備考

このメソッドは [`Symbolizer`](../symbolizer/) プロパティの値を上書きします。

### 関連項目

* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)



---
title: "VectorMapLayer.ImportSld"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorMapLayer メソッド。指定されたパスにある Styled Layer Descriptor ファイルからスタイルをインポートします。"
type: docs
weight: 60
url: /ja/net/aspose.gis.rendering/vectormaplayer/importsld/
---
## ImportSld(string, SldImportOptions) {#importsld_1}

指定されたパスにある Styled Layer Descriptor ファイルからスタイルをインポートします。

```csharp
public void ImportSld(string path, SldImportOptions options = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | Styled Layer Descriptor ファイルへのパスです。 |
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

---

## ImportSld(AbstractPath, SldImportOptions) {#importsld}

指定されたパスにある Styled Layer Descriptor ファイルからスタイルをインポートします。

```csharp
public void ImportSld(AbstractPath path, SldImportOptions options = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | Styled Layer Descriptor ファイルへのパスです。 |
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

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [SldImportOptions](../../../aspose.gis.rendering.sld/sldimportoptions/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)



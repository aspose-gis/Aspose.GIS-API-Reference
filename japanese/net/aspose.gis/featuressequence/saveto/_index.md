---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FeaturesSequence メソッド。フィーチャシーケンスをレイヤーに保存します。"
type: docs
weight: 50
url: /ja/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

フィーチャシーケンスをレイヤーに保存します。

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| destinationPath | String | 出力レイヤーへのパス。 |
| destinationDriver | FileDriver | 出力レイヤー用のフォーマットドライバー。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 任意の引数は `null` です。 |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | ソース空間参照系からターゲット空間参照系へのフィーチャジオメトリの変換に失敗しました。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

フィーチャシーケンスをレイヤーに保存します。

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| destinationPath | AbstractPath | 出力レイヤーへのパス。 |
| destinationDriver | FileDriver | 出力レイヤー用のフォーマットドライバー。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | ソース空間参照系からターゲット空間参照系へのフィーチャジオメトリの変換に失敗しました。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

フィーチャシーケンスをレイヤーに保存します。

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| destinationPath | String | 出力レイヤーへのパス。 |
| destinationDriver | FileDriver | 出力レイヤー用のフォーマットドライバー。 |
| オプション | SavingOptions | 保存手順のオプション。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | ソース空間参照系からターゲット空間参照系へのフィーチャジオメトリの変換に失敗しました。 |
| NotSupportedException | *options* で指定された空間参照系は *destinationDriver* ではサポートされていません。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

フィーチャシーケンスをレイヤーに保存します。

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| destinationPath | AbstractPath | 出力レイヤーへのパス。 |
| destinationDriver | FileDriver | 出力レイヤー用のフォーマットドライバー。 |
| オプション | SavingOptions | 保存手順のオプション。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | ソース空間参照系からターゲット空間参照系へのフィーチャジオメトリの変換に失敗しました。 |
| NotSupportedException | *options* で指定された空間参照系は *destinationDriver* ではサポートされていません。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)



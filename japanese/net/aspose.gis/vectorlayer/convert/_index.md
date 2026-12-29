---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。レイヤーを別の形式に変換します。"
type: docs
weight: 220
url: /ja/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

レイヤーを別の形式に変換します。

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sourcePath | String | 変換されるレイヤーへのパス。 |
| sourceDriver | FileDriver | ソースレイヤー用のフォーマットドライバーです。 |
| destinationPath | String | 変換の結果として作成されるレイヤーへのパス。 |
| destinationDriver | FileDriver | 宛先レイヤー用のフォーマットドライバーです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | いずれかのパスが `null` です。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

レイヤーを別の形式に変換します。

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sourcePath | AbstractPath | 変換されるレイヤーへのパス。 |
| sourceDriver | FileDriver | ソースレイヤー用のフォーマットドライバーです。 |
| destinationPath | AbstractPath | 変換の結果として作成されるレイヤーへのパス。 |
| destinationDriver | FileDriver | 宛先レイヤー用のフォーマットドライバーです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | いずれかのパスが `null` です。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

レイヤーを別の形式に変換します。

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sourcePath | String | 変換されるレイヤーへのパス。 |
| sourceDriver | FileDriver | ソースレイヤー用のフォーマットドライバーです。 |
| destinationPath | String | 変換の結果として作成されるレイヤーへのパス。 |
| destinationDriver | FileDriver | 宛先レイヤー用のフォーマットドライバーです。 |
| オプション | ConversionOptions | 変換手順のオプションです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | いずれかのパスが `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | *options* で指定された空間参照系は *destinationDriver* ではサポートされていません。 |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | ソース空間参照系からターゲット空間参照系へのフィーチャジオメトリの変換に失敗しました。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

レイヤーを別の形式に変換します。

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sourcePath | AbstractPath | 変換されるレイヤーへのパス。 |
| sourceDriver | FileDriver | ソースレイヤー用のフォーマットドライバーです。 |
| destinationPath | AbstractPath | 変換の結果として作成されるレイヤーへのパス。 |
| destinationDriver | FileDriver | 宛先レイヤー用のフォーマットドライバーです。 |
| オプション | ConversionOptions | 変換手順のオプションです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | いずれかのパスが `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | *options* で指定された空間参照系は *destinationDriver* ではサポートされていません。 |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | ソース空間参照系からターゲット空間参照系へのフィーチャジオメトリの変換に失敗しました。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



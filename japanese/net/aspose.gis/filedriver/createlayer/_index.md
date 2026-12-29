---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileDriver メソッド。レイヤーを作成し、追加書き込み用に開きます。"
type: docs
weight: 60
url: /ja/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(string path)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはベクターレイヤーを作成できません（[`CanCreateLayers`](../cancreatelayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(AbstractPath path)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはベクターレイヤーを作成できません（[`CanCreateLayers`](../cancreatelayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはベクターレイヤーを作成できません（[`CanCreateLayers`](../cancreatelayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーはベクターレイヤーを作成できません（[`CanCreateLayers`](../cancreatelayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | 空間参照系はドライバーでサポートされていません。[`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) を使用して、空間参照系がサポートされているか確認してください。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | 空間参照系はドライバーでサポートされていません。[`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) を使用して、空間参照系がサポートされているか確認してください。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | 空間参照系はドライバーでサポートされていません。[`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) を使用して、空間参照系がサポートされているか確認してください。 |
| NotSupportedException | ドライバーはベクターレイヤーを作成できません（[`CanCreateLayers`](../cancreatelayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../../vectorlayer/) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | 空間参照系はドライバーでサポートされていません。[`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) を使用して、空間参照系がサポートされているか確認してください。 |
| NotSupportedException | ドライバーはベクターレイヤーを作成できません（[`CanCreateLayers`](../cancreatelayers/) を参照）。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



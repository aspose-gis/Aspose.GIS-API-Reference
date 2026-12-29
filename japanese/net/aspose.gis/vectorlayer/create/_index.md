---
title: "VectorLayer.Create"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。レイヤーを作成し、新しいフィーチャの追加のために開きます"
type: docs
weight: 10
url: /ja/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

レイヤーを作成し、新しいフィーチャを追加できるように開きます。

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| ドライバー | FileDriver | 使用するドライバー。 |

### 戻り値

書き込み専用レイヤーです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

レイヤーを作成し、新しいフィーチャを追加できるように開きます。

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| ドライバー | FileDriver | 使用するドライバー。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

書き込み専用レイヤーです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

レイヤーを作成し、新しいフィーチャを追加できるように開きます。

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| ドライバー | FileDriver | 使用するドライバー。 |

### 戻り値

書き込み専用レイヤーです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

レイヤーを作成し、新しいフィーチャを追加できるように開きます。

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| ドライバー | FileDriver | 使用するドライバー。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

書き込み専用レイヤーです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへのフィーチャの書き込みエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| ドライバー | FileDriver | 使用するドライバー。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../) のインスタンス。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーは空間参照系をサポートしていません。空間参照系がサポートされているか確認するには、[`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) を使用してください。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| ドライバー | FileDriver | 使用するドライバー。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../) のインスタンス。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーは空間参照系をサポートしていません。空間参照系がサポートされているか確認するには、[`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) を使用してください。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | ファイルへのパス。 |
| ドライバー | FileDriver | 使用するドライバー。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../) のインスタンス。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーは空間参照系をサポートしていません。空間参照系がサポートされているか確認するには、[`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) を使用してください。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

レイヤーを作成し、追加書き込み用に開きます。

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | ファイルへのパス。 |
| ドライバー | FileDriver | 使用するドライバー。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

[`VectorLayer`](../) のインスタンス。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| [GisException](../../gisexception/) | ファイルへの/からのフィーチャの読み書きエラーです。 |
| IOException | I/O エラーが発生しました。 |
| NotSupportedException | ドライバーは空間参照系をサポートしていません。空間参照系がサポートされているか確認するには、[`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) を使用してください。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



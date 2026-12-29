---
title: "Dataset.Open"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Dataset メソッド。 データセットを開きます"
type: docs
weight: 20
url: /ja/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

データセットを開きます。

```csharp
public static Dataset Open(string path, FileDriver driver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | データセットへのパスです。 |
| ドライバー | FileDriver | 使用するドライバー。 |

### 戻り値

[`Dataset`](../) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

データセットを開きます。

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | データセットへのパスです。 |
| ドライバー | FileDriver | 使用するドライバー。 |

### 戻り値

[`Dataset`](../) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

データセットを開きます。

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | String | データセットへのパスです。 |
| ドライバー | FileDriver | 使用するドライバー。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`Dataset`](../) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

データセットを開きます。

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パス | AbstractPath | データセットへのパスです。 |
| ドライバー | FileDriver | 使用するドライバー。 |
| オプション | DriverOptions | ドライバー固有のオプション。 |

### 戻り値

[`Dataset`](../) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

データセットを開きます。

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 接続 | IDbConnection | データベースへの接続が開かれました。 |
| ドライバー | DatabaseDriver | 使用するドライバー。 |

### 戻り値

[`Dataset`](../) のインスタンスです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | データセットの読み取りエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)



---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileDriver メソッド。レイヤーを編集用に開きます。"
type: docs
weight: 70
url: /ja/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

レイヤーを編集用に開きます。

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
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
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルからフィーチャを読み取る際のエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

レイヤーを編集用に開きます。

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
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
| ArgumentException | Options object の型がこのドライバーに対して正しくありません。 |
| ArgumentNullException | パスは `null` です。 |
| [GisException](../../gisexception/) | ファイルからフィーチャを読み取る際のエラーです。 |
| NotSupportedException | ドライバーはレイヤーを編集できません。 |
| IOException | I/O エラーが発生しました。 |

## 備考

ドライバーはすべてのフィーチャを含む内部レイヤーを作成します。ただし、RAM の代わりにディスク領域を使用するオプションがあります。リソースをより最適に使用できるドライバーが存在します（特定のドライバーのドキュメントを参照）。また、ドライバーはレイヤーを作成および開くことができれば、レイヤーを編集することも可能です。

### 関連項目

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



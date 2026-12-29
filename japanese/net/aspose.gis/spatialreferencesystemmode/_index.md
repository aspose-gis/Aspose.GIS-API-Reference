---
title: "列挙型 SpatialReferenceSystemMode"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferenceSystemMode 列挙型。データベースで未知の SRS の場合に、空間参照システム (SRS) の書き込みモードを指定します。"
type: docs
weight: 4470
url: /ja/net/aspose.gis/spatialreferencesystemmode/
---
## SpatialReferenceSystemMode enumeration

データベースに未知の SRS の場合、空間参照系 (SRS) の書き込みモードを指定します。

```csharp
public enum SpatialReferenceSystemMode
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| ThrowException | `0` | データベースで未知の SRS の場合、例外をスローします。 |
| WriteInSystemTable | `1` | データベースで未知の SRS の場合、システムテーブルに SRS 情報を書き込みます。 |
| SetupToZero | `2` | データベースで未知の SRS の場合、ジオメトリの SRID を 'zero' に設定します。 |

### 関連項目

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



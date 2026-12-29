---
title: "Identifier.Epsg"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Identifier メソッド。epsgCode をコードとする EPSG 識別子を表す新しい Identifier を作成します。"
type: docs
weight: 20
url: /ja/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

コード *epsgCode* の EPSG 識別子を表す新しい Identifier を作成します。

```csharp
public static Identifier Epsg(int epsgCode)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| epsgCode | Int32 | Epsg コードです。 |

### 戻り値

[`AuthorityName`](../authorityname/) "EPSG" と [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/) *epsgCode* を使用した新しい識別子です。*epsgCode* が 0 未満の場合は `null` を返します；

### 関連項目

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)



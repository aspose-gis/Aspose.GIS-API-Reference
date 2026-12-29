---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。この SRS が有効かどうかを判定します。"
type: docs
weight: 240
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

この SRS が有効かどうかを判定します。

```csharp
public abstract bool Validate(out string errorMessage)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| errorMessage | String& | メソッドが `false` を返す場合、これは無効であることの説明です。 |

### 戻り値

SRS が有効な場合は `true`、それ以外は `false`。

## 備考

有効な SRS は有効な楕円体を持つ必要があります。 - Geographic SRS は東西軸がちょうど1つ、南北軸がちょうど1つ、オプションで上下軸を持つ必要があります（オプション軸は、Geographic SRS が 2D の Geographic SRS と垂直 SRS の複合体である場合に存在します）。 - Projected SRS は東西軸がちょうど1つ、南北軸がちょうど1つ、オプションで上下軸を持つ必要があります（オプション軸は、Projected SRS が 2D の Geographic SRS と垂直 SRS の複合体である場合に存在します）。 - Geocentric SRS は東西軸がちょうど1つ、南北軸がちょうど1つ、そして他の軸がちょうど1つ必要です。 - Vertical SRS は上下軸がちょうど1つ必要です。 - Local SRS は少なくとも1つの軸を持つ必要があります。軸の方向はメートルではありません。 - Compound SRS は有効な Geographic/Projected と有効な Vertical SRS の組み合わせでなければなりません。

### 関連項目

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



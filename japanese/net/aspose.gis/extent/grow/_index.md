---
title: "Extent.Grow"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Extent メソッド。 この範囲を拡張して引数を含むようにします。"
type: docs
weight: 160
url: /ja/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

この範囲を拡張し、引数を含むようにします。

```csharp
public void Grow(Extent extent)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 範囲 | 範囲 | 他の範囲。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | この範囲と引数の [`SpatialReferenceSystem`](../spatialreferencesystem/) は両方とも `null` ではなく、互いに等しくありません。 |

## 備考

この SRS の [`SpatialReferenceSystem`](../spatialreferencesystem/) が `null` の場合、引数の SRS で更新されます。

### 関連項目

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

この範囲を拡張し、指定された点を含むようにします。

```csharp
public void Grow(double x, double y)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| x | Double | 含める X 座標。 |
| y | Double | 含める Y 座標。 |

### 関連項目

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



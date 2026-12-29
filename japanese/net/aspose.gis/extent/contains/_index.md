---
title: "Extent.Contains"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Extent メソッド。この範囲が引数で定義された座標を含むかどうかを判定します。"
type: docs
weight: 120
url: /ja/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

この範囲が引数で定義された座標を含むかどうかを判断します。

```csharp
public bool Contains(double x, double y)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| x | Double | 座標の X。 |
| y | Double | 座標の Y。 |

### 戻り値

座標がバウンディングボックス内にあるかどうかを示す値。

## 備考

この[`Extent`](../)の境界上にある座標は、この[`Extent`](../)に含まれるとみなされます。

### 関連項目

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

この範囲が引数を含むかどうかを判断します。

```csharp
public bool Contains(Extent extent)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 範囲 | 範囲 | 別の範囲。 |

### 戻り値

この範囲が引数を含むかどうかを示す値。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | この範囲と引数の [`SpatialReferenceSystem`](../spatialreferencesystem/) は両方とも `null` ではなく、互いに等しくありません。 |

## 備考

この[`Extent`](../)の境界上にある座標は、この[`Extent`](../)に含まれるとみなされます。そのため、等しい範囲は互いに含むとみなされます。

### 関連項目

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

この範囲が引数を含むかどうかを判断します。

```csharp
public bool Contains(IGeometry geometry)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ジオメトリ | IGeometry | 包含性をテストするジオメトリ。 |

### 戻り値

この範囲が引数を含むかどうかを示す値。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | この範囲と引数の [`SpatialReferenceSystem`](../spatialreferencesystem/) は両方とも `null` ではなく、互いに等しくありません。 |

## 備考

この[`Extent`](../)の境界上にある座標は、この[`Extent`](../)に含まれるとみなされます。

### 関連項目

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



---
title: "LineString.LineString"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "LineString コンストラクタ。 LineString クラスの新しいインスタンスを初期化します"
type: docs
weight: 10
url: /ja/net/aspose.gis.geometries/linestring/linestring/
---
## LineString() {#constructor}

[`LineString`](../) クラスの新しいインスタンスを初期化します。

```csharp
public LineString()
```

### 関連項目

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(IEnumerable&lt;IPoint&gt;) {#constructor_2}

[`LineString`](../) クラスの新しいインスタンスを初期化します。

```csharp
public LineString(IEnumerable<IPoint> collection)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| コレクション | IEnumerable`1 | ポイントのコレクションです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | 任意のポイントが空である場合（その[`IsEmpty`](../../igeometry/isempty/) が `true` です）。 |

### 関連項目

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## LineString(ILineString) {#constructor_1}

[`LineString`](../) クラスの新しいインスタンスを初期化します。

```csharp
public LineString(ILineString other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | ILineString | データをコピーする元となる他のラインです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* interface [ILineString](../../ilinestring/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)



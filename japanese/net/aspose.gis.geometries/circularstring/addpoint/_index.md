---
title: "CircularString.AddPoint"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "CircularString メソッド。 円形文字列の末尾に点を追加します"
type: docs
weight: 120
url: /ja/net/aspose.gis.geometries/circularstring/addpoint/
---
## AddPoint(IPoint) {#addpoint}

`CircularString` の末尾にポイントを追加します。

```csharp
public void AddPoint(IPoint point)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ポイント | IPoint | 追加するポイントです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | 引数が空です（その[`IsEmpty`](../../igeometry/isempty/) が `true` です）。 |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)` このジオメトリのものと、引数の [`SpatialReferenceSystem`](../spatialreferencesystem/) はどちらも `null` ではなく、互いに等しくありません。 |

### 関連項目

* interface [IPoint](../../ipoint/)
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double) {#addpoint_1}

`CircularString` の末尾にポイントを追加します。

```csharp
public void AddPoint(double x, double y)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| x | Double | X 座標の値。 |
| y | Double | Y 座標の値。 |

### 関連項目

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double) {#addpoint_2}

`CircularString` の末尾にポイントを追加します。

```csharp
public void AddPoint(double x, double y, double z)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| x | Double | X 座標の値。 |
| y | Double | Y 座標の値。 |
| z | Double | Z 座標の値。 |

### 関連項目

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double, double) {#addpoint_3}

`CircularString` の末尾にポイントを追加します。

```csharp
public void AddPoint(double x, double y, double z, double m)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| x | Double | X 座標の値。 |
| y | Double | Y 座標の値。 |
| z | Double | Z 座標の値。 |
| m | Double | M 座標の値。 |

### 関連項目

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)



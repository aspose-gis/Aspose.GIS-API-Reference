---
title: "FeaturesSequence.WhereIntersects"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FeaturesSequence メソッド。他のフィーチャシーケンスのすべてのジオメトリのユニオンに基づいてフィーチャをフィルタリングします。"
type: docs
weight: 100
url: /ja/net/aspose.gis/featuressequence/whereintersects/
---
## WhereIntersects(FeaturesSequence) {#whereintersects_1}

他のフィーチャシーケンス内のすべてのジオメトリの合成に基づいてフィーチャをフィルタリングします。

```csharp
public FeaturesSequence WhereIntersects(FeaturesSequence sequence)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| シーケンス | FeaturesSequence | 他のフィーチャシーケンス。 |

### 戻り値

他のフィーチャシーケンスのすべてのジオメトリのユニオンと交差するフィーチャ。

### 関連項目

* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## WhereIntersects(IGeometry) {#whereintersects_2}

提供されたジオメトリに基づいてフィーチャをフィルタリングします。

```csharp
public virtual FeaturesSequence WhereIntersects(IGeometry geometry)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ジオメトリ | IGeometry | フィルタジオメトリ。 |

### 戻り値

提供されたジオメトリと交差するフィーチャ。

### 関連項目

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## WhereIntersects(Extent) {#whereintersects}

範囲に基づいてフィーチャをフィルタリングします。

```csharp
public virtual FeaturesSequence WhereIntersects(Extent extent)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 範囲 | 範囲 | フィルター範囲。 |

### 戻り値

提供されたジオメトリと交差するフィーチャ。

### 関連項目

* class [Extent](../../extent/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)



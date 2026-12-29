---
title: "VectorLayer.Add"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。VectorLayers の Driver がサポートしている場合、レイヤーに新しいフィーチャを追加します。"
type: docs
weight: 80
url: /ja/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

[`VectorLayer`](../) の [`Driver`](../driver/) がサポートしている場合、レイヤーに新しいフィーチャを追加します。

```csharp
public virtual void Add(Feature feature)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| feature | Feature | 追加するフィーチャ。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーが読み取り専用の場合にスローされます。 |

### 関連項目

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

[`VectorLayer`](../) の [`Driver`](../driver/) がサポートしている場合、指定されたスタイルで新しいフィーチャをレイヤーに追加します。

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| feature | Feature | 追加するフィーチャ。 |
| style | IFeatureStyle | フィーチャのスタイル。スタイルがないことを示すには `null` を使用します。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーがスタイルをサポートしていない、または読み取り専用の場合にスローされます。 |
| InvalidOperationException | 編集可能なレイヤーがスタイルをサポートしていない場合にスローされます。 |
| ArgumentException | スタイルがドライバーのタイプと一致しない場合にスローされます。 |

### 関連項目

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



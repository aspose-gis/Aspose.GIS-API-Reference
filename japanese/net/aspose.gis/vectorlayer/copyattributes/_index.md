---
title: "VectorLayer.CopyAttributes"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。他の VectorLayer の属性をこのレイヤーにコピーします"
type: docs
weight: 110
url: /ja/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

他の [`VectorLayer`](../) の属性をこのレイヤーにコピーします。

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | 属性をコピーする元となるフィーチャーシーケンス。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 入力レイヤーは `null` です。 |

### 関連項目

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

他の [`VectorLayer`](../) の属性をこのレイヤーにコピーします。

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | 属性をコピーする元となるフィーチャーシーケンス。 |
| converter | IAttributesConverter | 属性を一つずつ処理するカスタム [`IAttributesConverter`](../../iattributesconverter/) のインスタンスです。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 入力レイヤーは `null` です。 |

### 関連項目

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



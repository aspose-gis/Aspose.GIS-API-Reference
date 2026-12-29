---
title: "IRasterValues.Item"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IRasterValues プロパティ。バンド値を double 型として取得します"
type: docs
weight: 10
url: /ja/net/aspose.gis.raster/irastervalues/item/
---
## IRasterValues indexer

`double` 型としてバンド値を取得します。

```csharp
public double this[int bandIndex] { get; }
```

| パラメーター | 説明 |
| --- | --- |
| bandIndex | バンドのインデックスです。番号は0から始まります。 |

### 戻り値

変換された値です。

## 備考

バンドタイプが RawBits の場合は、例外を回避するために [`AsRawBits`](../asrawbits/) メソッドの使用を検討してください。

### 関連項目

* interface [IRasterValues](../)
* namespace [Aspose.Gis.Raster](../../irastervalues/)
* assembly [Aspose.GIS](../../../)



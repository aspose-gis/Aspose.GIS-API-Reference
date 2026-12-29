---
title: "SpatialReferenceSystem.IsCompound"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem プロパティ。 この SRS が 2 つの SRS の合併である複合かどうかを返します。 複合 SRS における以下の SRS の組み合わせは有効とみなされます。 地理的 SRS と垂直 SRS の組み合わせの場合、複合 SRS のタイプは Geographic になります。 投影 SRS と垂直 SRS の組み合わせの場合、複合 SRS のタイプは Projected になります。 SRS の組み合わせが異なる場合、複合 SRS のタイプは Unknown になります。"
type: docs
weight: 130
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/
---
## SpatialReferenceSystem.IsCompound property

この SRS が複合（2 つの SRS の合成）かどうかを返します。複合 SRS で有効とみなされる組み合わせは次のとおりです：Geographic SRS + Vertical SRS の場合、複合 SRS のタイプは Geographic になります。Projected SRS + Vertical SRS の場合、複合 SRS のタイプは Projected になります。組み合わせが異なる場合、複合 SRS のタイプは Unknown になります。

```csharp
public virtual bool IsCompound { get; }
```

## 備考

WKT ではこれが COMPD_CS です。

### 関連項目

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



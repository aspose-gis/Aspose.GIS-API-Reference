---
title: "列挙型 SpatialReferenceSystemType"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. 空間参照系のタイプを表します"
type: docs
weight: 4720
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

空間参照系のタイプを表します。

```csharp
public enum SpatialReferenceSystemType
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| Unknown | `0` | デフォルト値です。これは、基になる SRS の無効な組み合わせを持つ複合 SRS の場合、[`Type`](../spatialreferencesystem/type/) から返される可能性があります。[`IsCompound`](../spatialreferencesystem/iscompound/) を参照してください。 |
| Geographic | `1` | 地理的 SRS は角度の経度と角度の緯度に基づいています。地理的 SRS は、[`AsGeographic`](../spatialreferencesystem/asgeographic/) メソッドを使用して [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) に変換できます。 |
| Geocentric | `2` | 地心座標系 SRS は、原点が地球中心にある三次元直交座標系です。地心座標系 SRS は、[`AsGeocentric`](../spatialreferencesystem/asgeocentric/) メソッドを使用して [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) に変換できます。 |
| Projected | `3` | 投影 SRS は線形 X と線形 Y に基づいています。これは、地理的 SRS に投影を適用した結果です。投影 SRS は、[`AsProjected`](../spatialreferencesystem/asprojected/) メソッドを使用して [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) に変換できます。 |
| Vertical | `4` | 垂直 SRS は線形の高さ座標を表します。垂直 SRS は、[`AsVertical`](../spatialreferencesystem/asvertical/) メソッドを使用して [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) に変換できます。 |
| Local | `5` | ローカル SRS は座標を地球以外の何らかのオブジェクトに関連付けます。ローカル SRS は、[`AsLocal`](../spatialreferencesystem/aslocal/) メソッドを使用して [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) に変換できます。 |

### 関連項目

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



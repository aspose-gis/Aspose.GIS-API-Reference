---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing 名前空間は、空間参照座標参照系を操作するためのクラスを提供します。"
type: docs
weight: 750
url: /ja/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` 名前空間は 空間参照（座標参照系）を扱うためのクラスを提供します。

## クラス

| クラス | 説明 |
| --- | --- |
| [Axis](./axis/) | 軸は SRS の 1 次元を表します。 |
| [BursaWolfParameters](./bursawolfparameters/) | 別の測地系へ変換するための Bursa-Wolf 公式のパラメータを含むクラスです。 |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | 複合 SRS は 2 つの基礎となる SRS を結合しますが、いずれも複合であってはなりません。 |
| [Ellipsoid](./ellipsoid/) | 楕円体は、地球を近似する楕円体を表します。 |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | ジオセントリック SRS は、原点が地球中心にある 3 次元デカルト SRS です。 |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | ジオセントリック SRS を作成するためのパラメータです。パラメータには妥当なデフォルトが設定されているため、いくつかだけを指定すれば構いません。任意のパラメータに `null` を割り当てた場合、デフォルト値が使用されます。 |
| [GeographicDatum](./geographicdatum/) | 測地系は経度と緯度を地球上の特定の場所に結び付けます。 |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | 地理的 SRS は経度と緯度に基づく SRS です。地理的 SRS は 2 次元または 3 次元にできます。地理的 SRS が 3 次元の場合、実際には 2 次元の SRS と垂直 SRS からなる複合 SRS です。 |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | 地理的 SRS を作成するためのパラメータです。パラメータには妥当なデフォルトが設定されているため、いくつかだけを指定すれば構いません。任意のパラメータに `null` を割り当てた場合、デフォルト値が使用されます。 |
| [IdentifiableObject](./identifiableobject/) | EPSG コードと名前を持つ可能性のあるオブジェクトを表します。 |
| [Identifier](./identifier/) | 識別子を表します。これはオブジェクトの外部記述への参照です。WKT から SRS を作成する場合、[`Identifier`](../aspose.gis.spatialreferencing/identifier/) は "AUTHORITY" キーワードに対応します。 |
| [LocalDatum](./localdatum/) | ローカル空間参照系で測定に使用される方法を示します。 |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | ローカル SRS は地球ではなく、あるオブジェクトに関連する座標です。 |
| [PrimeMeridian](./primemeridian/) | 本初子午線は、経度が 0 と定義される子午線を表します。 |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | 投影 SRS は、地理的 SRS に投影を適用した結果です。投影 SRS は 2 次元または 3 次元にできます。投影 SRS が 3 次元の場合、実際には 2 次元の投影 SRS と 1 次元の垂直 SRS からなる複合 SRS です。 |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | 投影 SRS を作成するためのパラメータです。いくつかのパラメータにはデフォルトがあります。いくつかのパラメータには妥当なデフォルトが設定されているため、これらだけを指定すれば構いません。これらのパラメータに `null` を割り当てた場合、デフォルト値が使用されます。[`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) と [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) にはデフォルトがなく、これらのプロパティには `null` でない値を設定する必要があります。 |
| [Projection](./projection/) | パラメータ付きの投影法を表し、(longitude, latitude) を (x, y) に変換します。 |
| [SpatialReferenceSystem](./spatialreferencesystem/) | 空間参照系は座標を地球上の場所にマッピングします。SRS にはさまざまなタイプがあり、[`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/) を参照してください。さらに、SRS のタイプが Geographic または Projected の場合、SRS は複合または単一になる可能性があり、[`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) を参照してください。 |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | 空間参照系変換は、ソースの空間参照系からターゲットの空間参照系へジオメトリを変換します。 |
| [TransformationException](./transformationexception/) | Transformation exception は、座標の変換中または変換作成中にエラーが発生したときにスローされます。 |
| [Unit](./unit/) | 測定単位を表します。 |
| [VerticalDatum](./verticaldatum/) | 垂直測定に使用される方法を示します。 |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | Vertical SRS は高さ座標を記述する一次元の SRS です。 |
## 列挙体

| 列挙体 | 説明 |
| --- | --- |
| [AxisDirection](./axisdirection/) | 軸方向は軸が指す方向を定義します。 |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | 地心座標系 SRS における軸の順序を表します。 |
| [GeographicAxisesOrder](./geographicaxisesorder/) | 地理座標系 SRS における軸の順序を表します。 |
| [ParameterType](./parametertype/) | [`Projection`](../aspose.gis.spatialreferencing/projection/) のパラメータのタイプを決定します。 |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | 地理座標系 SRS における軸の順序を表します。 |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | 空間参照系のタイプを表します。 |



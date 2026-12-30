---
title: "aspose.gis.spatialreferencing"
type: docs
weight: 790
url: /ja/python-net/aspose.gis.spatialreferencing/
---




## **Classes**
| **Class** | **Description** |
| :- | :- |
| [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) | 軸は SRS の 1 つの次元を表します。 |
| [BursaWolfParameters](/psd/python-net/aspose.gis.spatialreferencing/bursawolfparameters/) | 別のデータムに変換するための Bursa-Wolf 公式のパラメータを含むクラスです。 |
| [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/) | Compound SRS は 2 つの基礎となる SRS を結合しますが、どちらもコンパウンドにできません。 |
| [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid/) | Ellipsoid は、地球を近似する楕円体を表します。 |
| [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/) | Geocentric SRS は、地球中心を原点とする 3 次元のデカルト SRS です。 |
| [GeocentricSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/) | ジオセントリック SRS を作成するためのパラメータです。<br/>            パラメータは妥当なデフォルト値が設定されているため、いくつかだけを割り当てればよいです。<br/>            任意のパラメータに <see langword=\"null\" /> を割り当てた場合、デフォルト値が使用されます。 |
| [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum/) | Geographic datum は、経度と緯度を地球上の特定の場所に関連付けます。 |
| [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/) | Geographic SRS は、経度と緯度に基づく SRS です。<br/>            Geographic SRS は 2 次元または 3 次元にすることができます。<br/>            Geographic SRS が 3 次元の場合、実際には 2 次元 SRS と垂直 SRS からなるコンパウンド SRS です。 |
| [GeographicSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystemparameters/) | Geographic SRS を作成するためのパラメータです。<br/>            パラメータは妥当なデフォルト値が設定されているため、いくつかだけを割り当てればよいです。<br/>            任意のパラメータに <see langword=\"null\" /> を割り当てた場合、デフォルト値が使用されます。 |
| [IdentifiableObject](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/) | EPSG コードと名前を持つ可能性のあるオブジェクトを表します。 |
| [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier/) | 識別子を表します。これはオブジェクトの外部記述への参照です。<br/>            WKT から SRS を作成する場合、[Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier/) は \"AUTHORITY\" キーワードに対応します。 |
| [LocalDatum](/psd/python-net/aspose.gis.spatialreferencing/localdatum/) | ローカル空間参照系で測定に使用される方法を示します。 |
| [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem/) | ローカル SRS は地球ではなく、あるオブジェクトに関連する座標です。 |
| [PrimeMeridian](/psd/python-net/aspose.gis.spatialreferencing/primemeridian/) | PrimeMeridian は経度が 0 と定義される子午線を表します。 |
| [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/) | Projected SRS は地理的 SRS に投影を適用した結果です。<br/>            投影された SRS は 2 次元または 3 次元になる可能性があります。<br/>            投影された SRS が 3 次元の場合、実際には 2 次元投影 SRS と 1 次元垂直 SRS からなる複合 SRS です。 |
| [ProjectedSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/) | 投影 SRS を作成するためのパラメーターです。いくつかのパラメーターにはデフォルトがあります。<br/>            いくつかのパラメーターには妥当なデフォルトがあるため、必ずしもそれらだけを割り当てる必要はありません。<br/>            <see langword=\"null\" /> をそれらのパラメーターに割り当てた場合、デフォルト値が使用されます。<br/>            [ProjectedSpatialReferenceSystemParameters.projection_method_name](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/) と [ProjectedSpatialReferenceSystemParameters.base](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/) にはデフォルトがありません -<br/>            これらのプロパティには <see langword=\"null\" /> 以外の値を割り当てる必要があります。 |
| [Projection](/psd/python-net/aspose.gis.spatialreferencing/projection/) | パラメーター付きの投影法を表し、(経度, 緯度) を (x, y) に変換します。 |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | 空間参照系は座標を地球上の位置にマッピングします。<br/>            SRS にはさまざまなタイプがあり、[SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) を参照してください。<br/>            さらに、SRS のタイプが [SpatialReferenceSystemType.GEOGRAPHIC](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/) または<br/>            [SpatialReferenceSystemType.PROJECTED](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/) の場合、SRS は複合または単一になる可能性があり、[SpatialReferenceSystem.is_compound](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) を参照してください。 |
| [SpatialReferenceSystemTransformation](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) | 空間参照系変換は、ソースの空間参照系からターゲットの空間参照系へジオメトリを変換します。 |
| [TransformationException](/psd/python-net/aspose.gis.spatialreferencing/transformationexception/) | 座標の変換中または変換の作成中にエラーが発生した場合、Transformation 例外がスローされます。 |
| [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) | 測定単位を表します。 |
| [VerticalDatum](/psd/python-net/aspose.gis.spatialreferencing/verticaldatum/) | 垂直測定に使用される方法を示します。 |
| [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/) | Vertical SRS は高さ座標を記述する 1 次元の SRS です。 |
## **Enumerations**
| **Enumeration** | **Description** |
| :- | :- |
| [AxisDirection](/psd/python-net/aspose.gis.spatialreferencing/axisdirection/) | 軸方向は軸が指す方向を定義します。 |
| [GeocentricAxisesOrder](/psd/python-net/aspose.gis.spatialreferencing/geocentricaxisesorder/) | 地心 SRS における軸の順序を表します。 |
| [GeographicAxisesOrder](/psd/python-net/aspose.gis.spatialreferencing/geographicaxisesorder/) | 地理的 SRS における軸の順序を表します。 |
| [ParameterType](/psd/python-net/aspose.gis.spatialreferencing/parametertype/) | [Projection](/psd/python-net/aspose.gis.spatialreferencing/projection/) におけるパラメーターのタイプを決定します。 |
| [ProjectedAxisesOrder](/psd/python-net/aspose.gis.spatialreferencing/projectedaxisesorder/) | 地理的 SRS における軸の順序を表します。 |
| [SpatialReferenceSystemType](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/) | 空間参照系のタイプを表します。 |

---
title: "CsvOptions クラス"
type: docs
weight: 20
url: /ja/python-net/aspose.gis.formats.csv/csvoptions/
---

**Summary:** Driver-specific options for CSV format.

**Module:** [aspose.gis.formats.csv](/psd/python-net/aspose.gis.formats.csv/)

**Full Name:** aspose.gis.formats.csv.CsvOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [CsvOptions()](#CsvOptions__1) | 新しいインスタンスを作成します。 |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| close_linear_ring | bool | r/w | 各ジオメトリで未閉鎖の [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) を閉じるかどうかを判定します。デフォルトは <see langword="false" /> です。 |
| column_m | string | r/w | M 座標値を含む列の名前を取得または設定します。<br/>            デフォルトは <see langword=\"null\" /> です。 |
| column_wkt | string | r/w | ジオメトリを表す Well-Known Text を含む列の名前を取得または設定します。<br/>            デフォルトは <see langword=\"null\" /> です。 |
| column_x | string | r/w | X 座標値を含む列の名前を取得または設定します。<br/>            デフォルトは <see langword=\"null\" /> です。 |
| column_y | string | r/w | Y 座標値を含む列の名前を取得または設定します。<br/>            デフォルトは <see langword=\"null\" /> です。 |
| column_z | string | r/w | Z 座標値を含む列の名前を取得または設定します。<br/>            デフォルトは <see langword=\"null\" /> です。 |
| create_midpoints | bool | r/w | ジオメトリの各セグメントの中間に新しい点を追加するかどうかを判定します。デフォルトは <see langword="false" /> です。 |
| delete_near_points | bool | r/w | 各ジオメトリで近接点を削除するかどうかを判定します。デフォルトは <see langword="false" /> です。 |
| delete_near_points_distance | double | r/w | [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/) の距離を決定します。デフォルトは <see langword=\"0\" /> です。 |
| delimiter | 文字 | r/w | 値を区切るために使用されるデリミタ文字を取得または設定します。<br/>            デフォルトは ',' です。 |
| double_quote_escape | 文字 | r/w | 二重引用符のエスケープ文字として使用される文字を取得または設定します。<br/>            デフォルトは '\"' です。 |
| has_attribute_names | bool | r/w | 属性名を含むヘッダー行が存在するかどうかを決定します。<br/>            デフォルトは <see langword=\"true\" /> です。 |
| linearization_tolerance | double | r/w | 曲線ジオメトリを直線化するために使用する許容値です。 |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | ジオメトリが [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) に追加されるとき、または [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) から読み込まれるときに、M 座標に適用される [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)です。<br/>            デフォルト値は [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/) です。 |
| simplify_segments | bool | r/w | 各ジオメトリ内で同じセグメント上にあるポイントを削除するかどうかを決定します。デフォルトは <see langword=\"false\" /> です。 |
| simplify_segments_distance | double | r/w | [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/) の距離を決定します。デフォルトは <see langword=\"0\" /> です。 |
| start_line_number | int | r/w | データを読み取る際に最初になる行番号（ゼロベース）を取得または設定します。<br/>            デフォルトは 0 です。 |
| validate_geometries_on_write | bool | r/w | ジオメトリがレイヤーに追加される際に検証すべきかどうかを決定します。<br/>            <see langword=\"true\" /> に設定されている場合、ジオメトリがレイヤーに追加されるたびに [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) が呼び出され、検証が失敗した場合（[Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) が <see langword=\"false\" />）、[GisException](/psd/python-net/aspose.gis/gisexception/) がスローされます。 |
| write_polygons_as_lines | bool | r/w | ポリゴンまたはマルチポリゴンをラインストリングに変換できるかどうかを決定します。デフォルトは <see langword=\"false\" /> です。 |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | ジオメトリが [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) に追加されるとき、または [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) から読み込まれるときに、X および Y 座標に適用される [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)です。<br/>            デフォルト値は [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/) です。 |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | ジオメトリが [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) に追加されるとき、または [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) から読み込まれるときに、Z 座標に適用される [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)です。<br/>            デフォルト値は [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/) です。 |


### Constructor: CsvOptions() {#CsvOptions__1}


```
 CsvOptions() 
```

新しいインスタンスを作成します。


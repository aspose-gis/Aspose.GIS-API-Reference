---
title: "Aspose.Gis.Geometries"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Geometries ad alanı, geometri verilerini temsil eden sınıfları içerir."
type: docs
weight: 480
url: /tr/net/aspose.gis.geometries/
---
`Aspose.Gis.Geometries` ad alanı, geometri verilerini temsil eden sınıflar içerir.

## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [CircularString](./circularstring/) | Noktalar arasında dairesel ara değerleme (interpolasyon) içeren çoklu köşeli bir eğri. |
| [CompoundCurve](./compoundcurve/) | Ardışık eğrilerin bir dizisini temsil eden ve komşu eğrilerin uç noktalarında birleştiği bir eğri. |
| [Curve](./curve/) | Bir [`Curve`](../aspose.gis.geometries/curve/) bir dizi noktadır. |
| [CurvePolygon](./curvepolygon/) | 1 dış sınır ve 0 veya daha fazla iç sınırla tanımlanan bir düzlemsel yüzey. |
| [Geometry](./geometry/) | Geometriler hiyerarşisinin soyut kök sınıfı. |
| [GeometryCollection](./geometrycollection/) | Bir [`GeometryCollection`](../aspose.gis.geometries/geometrycollection/), bir veya daha fazla geometri içeren bir [`Geometry`](../aspose.gis.geometries/geometry/) koleksiyonudur. |
| [LinearRing](./linearring/) | Bir [`LinearRing`](../aspose.gis.geometries/linearring/), hem kapalı hem de basit bir [`LineString`](../aspose.gis.geometries/linestring/)dir. |
| [LineString](./linestring/) | Çoklu köşeli bir çizgi. |
| [MultiCurve](./multicurve/) | Bir [`MultiCurve`](../aspose.gis.geometries/multicurve/), elemanları [`Curve`](../aspose.gis.geometries/curve/) olan tek boyutlu bir [`GeometryCollection`](../aspose.gis.geometries/geometrycollection/)dır. |
| [MultiLineString](./multilinestring/) | Bir [`MultiLineString`](../aspose.gis.geometries/multilinestring/), elemanları [`LineString`](../aspose.gis.geometries/linestring/) olan tek boyutlu bir [`GeometryCollection`](../aspose.gis.geometries/geometrycollection/)dır. |
| [MultiPoint](./multipoint/) | Bir [`MultiPoint`](../aspose.gis.geometries/multipoint/), elemanları [`Point`](../aspose.gis.geometries/point/) olan tek boyutlu bir [`GeometryCollection`](../aspose.gis.geometries/geometrycollection/)dır. |
| [MultiPolygon](./multipolygon/) | Bir [`MultiPolygon`](../aspose.gis.geometries/multipolygon/), elemanları [`Polygon`](../aspose.gis.geometries/polygon/) olan tek boyutlu bir [`GeometryCollection`](../aspose.gis.geometries/geometrycollection/)dır. |
| [MultiSurface](./multisurface/) | Bir [`MultiSurface`](../aspose.gis.geometries/multisurface/), elemanları [`ISurface`](../aspose.gis.geometries/isurface/) olan tek boyutlu bir [`GeometryCollection`](../aspose.gis.geometries/geometrycollection/)dır. |
| [Point](./point/) | Bir [`Point`](../aspose.gis.geometries/point/), koordinat uzayında tek bir konumu temsil eder. |
| [Polygon](./polygon/) | Bir [`Polygon`](../aspose.gis.geometries/polygon/), 1 dış sınır ve 0 veya daha fazla iç sınırla tanımlanan bir düzlemsel yüzeydir. |
| [Surface](./surface/) | Bir [`Surface`](../aspose.gis.geometries/surface/), iki boyutlu bir geometrik nesnedir. |
## Arayüzler

| Arayüz | Açıklama |
| --- | --- |
| [ICircularString](./icircularstring/) | Noktalar arasında dairesel ara değerleme (interpolasyon) içeren çoklu köşeli bir eğri. |
| [ICompoundCurve](./icompoundcurve/) | Ardışık eğrilerin bir dizisini temsil eden ve komşu eğrilerin uç noktalarında birleştiği bir eğri. |
| [ICurve](./icurve/) | ICurve türü için bir arabirim [`ICurve`](../aspose.gis.geometries/icurve/) bir dizi noktadır. |
| [ICurvePolygon](./icurvepolygon/) | 1 dış sınır ve 0 veya daha fazla iç sınırla tanımlanan bir düzlemsel yüzey. |
| [IGeometry](./igeometry/) | Geometriler hiyerarşisinin arabirim kök sınıfı |
| [IGeometryCollection](./igeometrycollection/) | Bir [`IGeometryCollection`](../aspose.gis.geometries/igeometrycollection/) bir [`IGeometry`](../aspose.gis.geometries/igeometry/) olup, bir veya daha fazla geometriden oluşan bir koleksiyondur. |
| [ILinearRing](./ilinearring/) | Çoklu köşe halkası. |
| [ILineString](./ilinestring/) | Noktalar arasında doğrusal ara değerleme ile çoklu köşe eğrisi. |
| [IMultiCurve](./imulticurve/) | Bir [`MultiCurve`](../aspose.gis.geometries/multicurve/), elemanları [`Curve`](../aspose.gis.geometries/curve/) olan tek boyutlu bir [`GeometryCollection`](../aspose.gis.geometries/geometrycollection/)dır. |
| [IMultiLineString](./imultilinestring/) | Bir [`MultiLineString`](../aspose.gis.geometries/multilinestring/), elemanları [`LineString`](../aspose.gis.geometries/linestring/) olan tek boyutlu bir [`GeometryCollection`](../aspose.gis.geometries/geometrycollection/)dır. |
| [IMultiPoint](./imultipoint/) | Bir [`IMultiPoint`](../aspose.gis.geometries/imultipoint/) bir boyutlu bir [`IGeometryCollection`](../aspose.gis.geometries/igeometrycollection/) olup, öğeleri [`IPoint`](../aspose.gis.geometries/ipoint/) nesneleridir. |
| [IMultiPolygon](./imultipolygon/) | Bir [`IMultiPolygon`](../aspose.gis.geometries/imultipolygon/) bir boyutlu bir [`IGeometryCollection`](../aspose.gis.geometries/igeometrycollection/) olup, öğeleri [`IPolygon`](../aspose.gis.geometries/ipolygon/) nesneleridir. |
| [IMultiSurface](./imultisurface/) | Bir [`IMultiPolygon`](../aspose.gis.geometries/imultipolygon/) bir boyutlu bir [`IGeometryCollection`](../aspose.gis.geometries/igeometrycollection/) olup, öğeleri [`ISurface`](../aspose.gis.geometries/isurface/) nesneleridir. |
| [IPoint](./ipoint/) | Koordinat uzayında tek bir konum. |
| [IPolygon](./ipolygon/) | Sınırları doğrusal halkalarla tanımlanan bir [`IPolygon`](../aspose.gis.geometries/ipolygon/). |
| [ISurface](./isurface/) | Bir [`ISurface`](../aspose.gis.geometries/isurface/) iki boyutlu bir geometrik nesnedir. |
## Numaralandırma

| Numaralandırma | Açıklama |
| --- | --- |
| [GeometryDimension](./geometrydimension/) | Bir [`Geometry`](../aspose.gis.geometries/geometry/) nesnesinin topolojik boyutu. |
| [GeometryType](./geometrytype/) | Bir katmandaki geometrinin türü. |
| [WkbVariant](./wkbvariant/) | Well-Known Binary varyantı |
| [WktVariant](./wktvariant/) | Well-Known Text varyantı |



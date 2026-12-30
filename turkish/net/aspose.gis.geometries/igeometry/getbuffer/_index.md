---
title: "IGeometry.GetBuffer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry yöntemi. Bu geometrinin etrafında bir tampon bölgesi hesaplar"
type: docs
weight: 200
url: /tr/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

Bu geometrinin etrafında bir tampon bölge hesaplar.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| distance | Double | Tampon bölgesi genişliği (Mekansal Referans birimlerinde). |
| quadrantSegments | Int32 | 90 derecelik eğriliği yaklaşık olarak temsil etmek için kullanılan segment sayısı. Bu sayı ne kadar büyük olursa, eğrilerin o kadar iyi yaklaştırılması sağlanır. Varsayılan değer 30'dur. |

### Dönüş Değeri

Bu geometriden belirli bir mesafe içinde olan tüm noktaları temsil eden bir geometri. Sonuç türü ya [`Null`](../../geometry/null/), [`IPolygon`](../../ipolygon/) ya da [`IMultiPolygon`](../../imultipolygon/) olabilir.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |
| ArgumentOutOfRangeException | Quadrant segments 0'dan küçük veya eşittir. |

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



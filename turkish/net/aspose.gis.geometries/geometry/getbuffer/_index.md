---
title: "Geometry.GetBuffer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometri etrafında bir tampon bölgesi hesaplar"
type: docs
weight: 210
url: /tr/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

Bu geometrinin etrafında bir tampon bölge hesaplar.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| distance | Double | Tampon bölgesinin genişliği. |
| quadrantSegments | Int32 | 90 derecelik eğriliği yaklaşık olarak temsil etmek için kullanılan segment sayısı. Bu sayı ne kadar büyük olursa, eğrilerin o kadar iyi yaklaştırılması sağlanır. Varsayılan değer 30'dur. |

### Dönüş Değeri

Bu geometriden belirli bir mesafe içinde bulunan tüm noktaları temsil eden bir geometri. Sonuç türü ya [`Null`](../null/), [`IPolygon`](../../ipolygon/) ya da [`IMultiPolygon`](../../imultipolygon/) olabilir.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Bu geometri, işlemin tamamlanamamasına neden olacak şekilde geçersizdir. |
| ArgumentOutOfRangeException | Quadrant segments 0'dan küçük veya eşittir. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



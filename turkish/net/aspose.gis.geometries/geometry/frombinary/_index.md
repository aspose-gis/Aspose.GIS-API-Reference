---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bir geometrinin WellKnown Binary temsili üzerinden oluşturulmasını sağlar"
type: docs
weight: 470
url: /tr/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Bir geometriyi Well-Known Binary temsilinden oluşturur.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| wkb | Byte[] | Bir geometrinin Well-Known Binary temsili. |

### Dönüş Değeri

Argüman tarafından temsil edilen bir geometri.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman null. |
| NotSupportedException | Argüman desteklenmeyen bir tipte bir geometriyi temsil ediyor. |
| FormatException | Argüman geçerli bir Well-Known Binary değil. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Bir geometriyi Well-Known Binary temsilinden oluşturur.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| wkb | Byte[] | Bir geometrinin Well-Known Binary temsili. |
| spatialReferenceSystem | SpatialReferenceSystem | Geometriye atanacak Uzamsal Referans Sistemi. |

### Dönüş Değeri

Argüman tarafından temsil edilen bir geometri.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman null. |
| NotSupportedException | Argüman desteklenmeyen bir tipte bir geometriyi temsil ediyor. |
| FormatException | Argüman geçerli bir Well-Known Binary değil. |

## Açıklamalar

Geometri sonrasında fazladan bayt varsa, bir FormatException istisnası fırlatılır.

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



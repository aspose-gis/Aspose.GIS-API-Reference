---
title: "Extent.Grow"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Extent. Memperluas extent ini sehingga mencakup argumen"
type: docs
weight: 160
url: /id/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Memperluas ekstensi ini sehingga mencakup argumen.

```csharp
public void Grow(Extent extent)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| extent | Extent | Extent lain. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari extent ini dan argumen keduanya tidak `null` dan tidak sama satu sama lain. |

## Catatan

Jika [`SpatialReferenceSystem`](../spatialreferencesystem/) dari SRS ini adalah `null` maka akan diperbarui dengan SRS dari argumen.

### Lihat Juga

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Memperluas ekstensi ini sehingga mencakup titik yang ditentukan.

```csharp
public void Grow(double x, double y)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| x | Double | Koordinat X yang akan disertakan. |
| y | Double | Koordinat Y yang akan disertakan. |

### Lihat Juga

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



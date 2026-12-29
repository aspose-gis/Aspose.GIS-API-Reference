---
title: "Extent.Contains"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Extent. Menentukan apakah ekstensi ini berisi koordinat yang didefinisikan oleh argumen"
type: docs
weight: 120
url: /id/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Menentukan apakah ekstensi ini berisi koordinat yang didefinisikan oleh argumen.

```csharp
public bool Contains(double x, double y)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| x | Double | X dari koordinat. |
| y | Double | Y dari koordinat. |

### Nilai Kembali

Nilai, yang menunjukkan apakah koordinat berada di dalam kotak pembatas.

## Catatan

Koordinat yang terletak pada batas dari [`Extent`](../) dianggap berada di dalam [`Extent`](../).

### Lihat Juga

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Menentukan apakah ekstensi ini berisi argumen.

```csharp
public bool Contains(Extent extent)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| extent | Extent | Extent lain. |

### Nilai Kembali

Nilai, yang menunjukkan apakah ekstensi ini mengandung argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari extent ini dan argumen keduanya tidak `null` dan tidak sama satu sama lain. |

## Catatan

Koordinat yang terletak pada batas dari [`Extent`](../) dianggap berada di dalam [`Extent`](../). Karena alasan ini, ekstensi yang sama dianggap mengandung satu sama lain.

### Lihat Juga

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Menentukan apakah ekstensi ini berisi argumen.

```csharp
public bool Contains(IGeometry geometry)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| geometri | IGeometry | Geometri untuk menguji keberadaan. |

### Nilai Kembali

Nilai, yang menunjukkan apakah ekstensi ini mengandung argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari extent ini dan argumen keduanya tidak `null` dan tidak sama satu sama lain. |

## Catatan

Koordinat yang terletak pada batas dari [`Extent`](../) dianggap berada di dalam [`Extent`](../).

### Lihat Juga

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



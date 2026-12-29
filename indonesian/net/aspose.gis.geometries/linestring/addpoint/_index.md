---
title: "Metode LineString. Menambahkan sebuah titik ke akhir garis"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "titik"
type: docs
weight: 110
url: /id/net/aspose.gis.geometries/linestring/addpoint/
---
## AddPoint(IPoint) {#addpoint}

Menambahkan sebuah titik ke akhir garis.

```csharp
public void AddPoint(IPoint point)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| IPoint | Titik yang akan ditambahkan. | Argumen tersebut kosong ([`IsEmpty`](../../igeometry/isempty/) nya `true`). |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen tersebut bernilai `null`. |
| ArgumentException | Argumen kosong (yang [`IsEmpty`](../../igeometry/isempty/) adalah `true`). |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometri ini dan [`SpatialReferenceSystem`](../spatialreferencesystem/) dari argumen keduanya tidak `null` dan tidak sama satu sama lain.` |

### Lihat Juga

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double) {#addpoint_1}

Menambahkan sebuah titik ke akhir garis.

```csharp
public void AddPoint(double x, double y)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| x | Double | Nilai untuk koordinat X. |
| y | Double | Nilai untuk koordinat Y. |

### Lihat Juga

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double) {#addpoint_2}

Menambahkan sebuah titik ke akhir garis.

```csharp
public void AddPoint(double x, double y, double z)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| x | Double | Nilai untuk koordinat X. |
| y | Double | Nilai untuk koordinat Y. |
| z | Double | Nilai untuk koordinat Z. |

### Lihat Juga

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double, double) {#addpoint_3}

Menambahkan sebuah titik ke akhir garis.

```csharp
public void AddPoint(double x, double y, double z, double m)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| x | Double | Nilai untuk koordinat X. |
| y | Double | Nilai untuk koordinat Y. |
| z | Double | Nilai untuk koordinat Z. |
| m | Double | Nilai untuk koordinat M. |

### Lihat Juga

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)



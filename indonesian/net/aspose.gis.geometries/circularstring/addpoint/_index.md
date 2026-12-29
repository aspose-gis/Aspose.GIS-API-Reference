---
title: "CircularString.AddPoint"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode CircularString. Menambahkan sebuah titik ke akhir circular string"
type: docs
weight: 120
url: /id/net/aspose.gis.geometries/circularstring/addpoint/
---
## AddPoint(IPoint) {#addpoint}

Menambahkan sebuah titik ke akhir circular string.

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
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double) {#addpoint_1}

Menambahkan sebuah titik ke akhir circular string.

```csharp
public void AddPoint(double x, double y)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| x | Double | Nilai untuk koordinat X. |
| y | Double | Nilai untuk koordinat Y. |

### Lihat Juga

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double) {#addpoint_2}

Menambahkan sebuah titik ke akhir circular string.

```csharp
public void AddPoint(double x, double y, double z)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| x | Double | Nilai untuk koordinat X. |
| y | Double | Nilai untuk koordinat Y. |
| z | Double | Nilai untuk koordinat Z. |

### Lihat Juga

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double, double) {#addpoint_3}

Menambahkan sebuah titik ke akhir circular string.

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

* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)



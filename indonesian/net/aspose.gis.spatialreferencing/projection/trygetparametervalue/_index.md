---
title: "Projection.TryGetParameterValue"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Projection. Mendapatkan parameter dengan nama yang ditentukan dari proyeksi ini. Jika tidak ada parameter tersebut mengembalikan null"
type: docs
weight: 60
url: /id/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Mendapatkan parameter dengan nama yang ditentukan dari proyeksi ini. Jika tidak ada parameter tersebut - mengembalikan `null`.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | String | Nama parameter. |
| type | ParameterType | Jenis parameter. Menentukan faktor unit yang akan diterapkan: jika tipe adalah Linear maka [`LinearParametersUnit`](../linearparametersunit/) akan diterapkan dan hasilnya dalam meter. jika tipe adalah Angular maka [`AngularParametersUnit`](../angularparametersunit/) akan diterapkan dan hasilnya dalam radian. jika tipe adalah Other nilai parameter akan dikembalikan 'as is'. |

### Nilai Kembali

Parameter dengan nama yang ditentukan atau `null` jika tidak ada.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen bernilai null. |

### Lihat Juga

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)



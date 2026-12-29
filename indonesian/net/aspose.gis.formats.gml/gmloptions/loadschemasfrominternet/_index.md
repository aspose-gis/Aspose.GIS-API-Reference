---
title: "GmlOptions.LoadSchemasFromInternet"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti GmlOptions. Menentukan apakah Aspose.GIS diizinkan memuat skema XML dari Internet. Jika disetel ke false, skema dengan URI absolut yang tidak dimulai dengan file// tidak akan dimuat. Defaultnya false."
type: docs
weight: 20
url: /id/net/aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/
---
## GmlOptions.LoadSchemasFromInternet property

Menentukan apakah Aspose.GIS diizinkan memuat skema XML dari Internet. Jika disetel ke `false`, skema dengan URI absolut yang tidak dimulai dengan 'file://' tidak akan dimuat. Defaultnya adalah `false`.

```csharp
public bool LoadSchemasFromInternet { get; set; }
```

## Catatan

Aspose.GIS menggunakan skema XML dari file GML untuk membuat [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). File skema XML dapat didistribusikan bersama file GML atau dapat berada di Internet. Pada kasus pertama, Anda perlu mengatur opsi ini ke `true` agar Aspose.GIS dapat memuat skema XML.

### Lihat Juga

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



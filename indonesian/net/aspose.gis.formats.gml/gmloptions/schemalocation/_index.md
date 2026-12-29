---
title: "GmlOptions.SchemaLocation"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti GmlOptions. Daftar pasangan URI yang dipisahkan spasi. URI pertama dalam setiap pasangan adalah URI namespace, URI kedua adalah Path ke skema XML namespace tersebut. Jika disetel ke null, GmlDriver akan mencoba membaca schemaLocation dari elemen root dokumen. Defaultnya null."
type: docs
weight: 50
url: /id/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Daftar pasangan URI yang dipisahkan spasi. URI pertama dalam setiap pasangan adalah URI namespace, URI kedua adalah Path ke skema XML namespace tersebut. Jika disetel ke `null`, [`GmlDriver`](../../gmldriver/) akan mencoba membaca schemaLocation dari elemen root dokumen. Defaultnya `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Catatan

Aspose.GIS menggunakan skema XML dari file GML untuk membuat [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). Secara default, lokasi skema diambil dari atribut schemaLocation. Jika tidak ada atribut tersebut atau menunjuk ke lokasi yang tidak valid, Aspose.GIS akan gagal membaca file GML. Dalam kasus ini - atur opsi ini, sehingga Aspose.GIS dapat memuat skema.

## Contoh

"http://site.com/namespace http://site.com/schema.xsd"

### Lihat Juga

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



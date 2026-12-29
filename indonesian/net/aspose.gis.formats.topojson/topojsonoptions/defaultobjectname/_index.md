---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti TopoJsonOptions. Nama objek tempat fitur ditempatkan secara default"
type: docs
weight: 20
url: /id/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

Nama objek tempat fitur-fitur ditempatkan secara default.

```csharp
public string DefaultObjectName { get; set; }
```

## Catatan

Ini adalah opsi penulisan - tidak memengaruhi pembacaan. TopoJSON dapat berisi sejumlah objek bernama. Setiap objek tersebut dapat berisi banyak fitur. Untuk menentukan objek mana yang akan menampung fitur Anda, gunakan properti [`ObjectNameAttribute`](../objectnameattribute/). Jika atribut dengan nama [`ObjectNameAttribute`](../objectnameattribute/) bernilai `null` atau tidak diatur untuk suatu fitur, fitur tersebut ditambahkan ke objek dengan nama `DefaultObjectName`. Jika atribut dengan nama [`ObjectNameAttribute`](../objectnameattribute/) tidak ada dalam koleksi [`Attributes`](../../../aspose.gis/vectorlayer/attributes/), semua fitur dimasukkan ke dalam objek dengan nama [`ObjectNameAttribute`](../objectnameattribute/). Nilai default adalah "unnamed".

### Lihat Juga

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)



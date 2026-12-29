---
title: "TopoJsonOptions.Transform"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti TopoJsonOptions. Menentukan objek transformasi yang digunakan untuk mengkuantisasi koordinat dan melakukan delta‑encode pada busur dalam TopoJSON output"
type: docs
weight: 60
url: /id/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Menentukan objek transformasi yang digunakan untuk mengkuantisasi koordinat dan melakukan delta-encoding pada busur dalam TopoJSON keluaran.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Catatan

Ini adalah opsi penulisan - tidak memengaruhi pembacaan. Opsi ini bersifat saling eksklusif dengan [`QuantizationNumber`](../quantizationnumber/) - hanya satu dari dua opsi ini yang dapat tidak `null`. Jika opsi ini tidak `null` - koordinat TopoJSON output akan dikuantisasi dan busur akan delta‑encoded dengan objek transformasi yang ditentukan. Lihat spesifikasi TopoJSON untuk detail lebih lanjut tentang objek transformasi. Nilai default adalah `null`.

### Lihat Juga

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)



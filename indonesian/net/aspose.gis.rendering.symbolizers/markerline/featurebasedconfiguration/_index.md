---
title: "MarkerLine.FeatureBasedConfiguration"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti MarkerLine. Sebuah callback yang digunakan untuk mengkonfigurasi simbolizer ini sebelum merender sebuah fitur"
type: docs
weight: 20
url: /id/net/aspose.gis.rendering.symbolizers/markerline/featurebasedconfiguration/
---
## MarkerLine.FeatureBasedConfiguration property

Callback yang digunakan untuk mengkonfigurasi simbolizer ini sebelum merender fitur.

```csharp
public Action<Feature, MarkerLine> FeatureBasedConfiguration { get; set; }
```

## Catatan

Callback ini dipanggil sebelum merender setiap fitur. Ia menerima sebuah fitur yang akan dirender dan sebuah klon dari simbolizer ini. Dengan mengubah properti klon, dimungkinkan untuk memperbarui perilaku simbolizer berdasarkan atribut fitur.

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerLine](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markerline/)
* assembly [Aspose.GIS](../../../)



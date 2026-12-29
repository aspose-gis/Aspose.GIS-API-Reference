---
title: "MarkerPatternFill.FeatureBasedConfiguration"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti MarkerPatternFill. Callback yang digunakan untuk mengonfigurasi simbolizer ini sebelum merender sebuah fitur"
type: docs
weight: 20
url: /id/net/aspose.gis.rendering.symbolizers/markerpatternfill/featurebasedconfiguration/
---
## MarkerPatternFill.FeatureBasedConfiguration property

Callback yang digunakan untuk mengkonfigurasi simbolizer ini sebelum merender fitur.

```csharp
public Action<Feature, MarkerPatternFill> FeatureBasedConfiguration { get; set; }
```

## Catatan

Callback ini dipanggil sebelum merender setiap fitur. Ia menerima sebuah fitur yang akan dirender dan sebuah klon dari simbolizer ini. Dengan mengubah properti klon, dimungkinkan untuk memperbarui perilaku simbolizer berdasarkan atribut fitur.

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerPatternFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markerpatternfill/)
* assembly [Aspose.GIS](../../../)



---
title: "SimpleFill.FeatureBasedConfiguration"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti SimpleFill. Callback yang digunakan untuk mengkonfigurasi simbolizer ini sebelum merender fitur"
type: docs
weight: 20
url: /id/net/aspose.gis.rendering.symbolizers/simplefill/featurebasedconfiguration/
---
## SimpleFill.FeatureBasedConfiguration property

Callback yang digunakan untuk mengkonfigurasi simbolizer ini sebelum merender fitur.

```csharp
public Action<Feature, SimpleFill> FeatureBasedConfiguration { get; set; }
```

## Catatan

Callback ini dipanggil sebelum merender setiap fitur. Ia menerima sebuah fitur yang akan dirender dan sebuah klon dari simbolizer ini. Dengan mengubah properti klon, dimungkinkan untuk memperbarui perilaku simbolizer berdasarkan atribut fitur.

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simplefill/)
* assembly [Aspose.GIS](../../../)



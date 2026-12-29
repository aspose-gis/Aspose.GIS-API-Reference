---
title: "SimpleLine.FeatureBasedConfiguration"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti SimpleLine. Callback yang digunakan untuk mengkonfigurasi simbolizer ini sebelum merender fitur"
type: docs
weight: 60
url: /id/net/aspose.gis.rendering.symbolizers/simpleline/featurebasedconfiguration/
---
## SimpleLine.FeatureBasedConfiguration property

Callback yang digunakan untuk mengkonfigurasi simbolizer ini sebelum merender fitur.

```csharp
public Action<Feature, SimpleLine> FeatureBasedConfiguration { get; set; }
```

## Catatan

Callback ini dipanggil sebelum merender setiap fitur. Ia menerima sebuah fitur yang akan dirender dan sebuah klon dari simbolizer ini. Dengan mengubah properti klon, dimungkinkan untuk memperbarui perilaku simbolizer berdasarkan atribut fitur.

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLine](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simpleline/)
* assembly [Aspose.GIS](../../../)



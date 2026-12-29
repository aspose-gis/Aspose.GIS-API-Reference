---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti SimpleLabeling. Callback yang digunakan untuk mengonfigurasi pelabelan ini sebelum menangani sebuah fitur"
type: docs
weight: 20
url: /id/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

Callback yang digunakan untuk mengonfigurasi pelabelan ini sebelum menangani sebuah fitur.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## Catatan

Callback ini dipanggil sebelum memberi label pada setiap fitur. Ia menerima sebuah fitur yang akan diberi label dan klon dari pelabelan ini. Dengan mengubah properti klon, dimungkinkan untuk memperbarui perilaku pelabelan berdasarkan atribut fitur.

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)



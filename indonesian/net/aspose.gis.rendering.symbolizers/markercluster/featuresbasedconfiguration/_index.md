---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti MarkerCluster. Callback yang digunakan untuk mengonfigurasi simbolizer ini sebelum merender pusat klaster"
type: docs
weight: 20
url: /id/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

Callback yang digunakan untuk mengkonfigurasi symbolizer ini sebelum merender pusat klaster.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## Catatan

Callback ini dipanggil sebelum merender setiap pusat klaster. Ia menerima fitur yang akan dirender dan sebuah klon dari simbolizer ini. Dengan mengubah properti klon, dimungkinkan memperbarui perilaku simbolizer berdasarkan atribut fitur.

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)



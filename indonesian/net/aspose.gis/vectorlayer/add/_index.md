---
title: "VectorLayer.Add"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorLayer. Menambahkan fitur baru ke lapisan jika didukung oleh Driver VectorLayers."
type: docs
weight: 80
url: /id/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Menambahkan fitur baru ke lapisan, jika didukung oleh [`VectorLayer`](../)'s [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| feature | Feature | Fitur yang akan ditambahkan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | dilemparkan jika lapisan bersifat read-only. |

### Lihat Juga

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Menambahkan fitur baru dengan gaya yang ditentukan ke lapisan, jika didukung oleh [`VectorLayer`](../)'s [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| feature | Feature | Fitur yang akan ditambahkan. |
| style | IFeatureStyle | Gaya fitur. Gunakan `null` untuk menunjukkan gaya yang hilang. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | dilemparkan jika lapisan tidak mendukung gaya atau lapisan bersifat read-only. |
| InvalidOperationException | dilemparkan jika lapisan yang dapat diedit tidak mendukung gaya. |
| ArgumentException | dilemparkan jika gaya tidak cocok dengan tipe driver. |

### Lihat Juga

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



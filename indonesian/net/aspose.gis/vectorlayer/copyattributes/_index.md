---
title: "VectorLayer.CopyAttributes"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorLayer. Menyalin atribut dari VectorLayer lain ke yang ini"
type: docs
weight: 110
url: /id/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Menyalin atribut dari [`VectorLayer`](../) lain ke yang ini.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Urutan fitur untuk menyalin atribut darinya. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan input adalah `null`. |

### Lihat Juga

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Menyalin atribut dari [`VectorLayer`](../) lain ke yang ini.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Urutan fitur untuk menyalin atribut darinya. |
| converter | IAttributesConverter | Sebuah instance dari custom [`IAttributesConverter`](../../iattributesconverter/) yang akan memproses atribut satu per satu. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan input adalah `null`. |

### Lihat Juga

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



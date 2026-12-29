---
title: "LabelingRule.CreateFilterRule"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode LabelingRule. Membuat aturan baru yang menerapkan labeling pada fitur setiap kali lolos filter"
type: docs
weight: 20
url: /id/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Membuat aturan baru yang menerapkan pelabelan pada fitur setiap kali melewati filter.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| filter | Func`2 | Menentukan kapan labeling harus digunakan. |
| labeling | Labeling | Labeling yang akan diterapkan. |

### Nilai Kembali

Objek LabelingRule baru.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Filter adalah `null`. |

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)



---
title: "Rule.CreateFilterRule"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Rule. Membuat aturan baru yang menerapkan simbolizer ke fitur setiap kali melewati filter"
type: docs
weight: 20
url: /id/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Membuat aturan baru yang menerapkan simbolizer pada fitur setiap kali melewati filter.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| filter | Func`2 | Menentukan kapan simbolizer harus digunakan. |
| symbolizer | VectorSymbolizer | Symbolizer yang diterapkan. |

### Nilai Kembali

Objek Rule Baru.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Filter adalah `null`. |

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)



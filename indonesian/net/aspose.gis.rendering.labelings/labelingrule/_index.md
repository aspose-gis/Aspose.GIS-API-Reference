---
title: "Kelas LabelingRule"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Rendering.Labelings.LabelingRule. Aturan yang ditentukan pengguna untuk RuleBasedLabeling"
type: docs
weight: 4080
url: /id/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

Aturan yang ditentukan pengguna untuk [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Menentukan apakah "filter-rule" harus menerapkan pelabelan pada fitur. Jika mengembalikan `true` pelabelan digunakan; jika tidak, fitur dilewati. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Mendapatkan nilai yang menunjukkan apakah aturan ini adalah "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Mendapatkan nilai yang menunjukkan apakah aturan ini adalah "filter-rule". |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Pelabelan yang akan diterapkan pada fitur. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Membuat aturan baru yang menerapkan pelabelan pada fitur setiap kali tidak cocok dengan aturan filter apa pun. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Membuat aturan baru yang menerapkan pelabelan pada fitur setiap kali melewati filter. |

### Lihat Juga

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)



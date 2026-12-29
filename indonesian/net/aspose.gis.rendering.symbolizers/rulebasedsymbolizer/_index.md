---
title: "Kelas RuleBasedSymbolizer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer. Menerapkan symbolizer ke geometri fitur sesuai dengan aturan yang ditentukan pengguna."
type: docs
weight: 4380
url: /id/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

Menerapkan simbolizer ke geometri fitur sesuai dengan aturan yang ditentukan pengguna.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | Konstruktor default. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | Mendapatkan jumlah aturan. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | Mendapatkan aturan pada indeks yang ditentukan. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | Menambahkan sebuah aturan. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Menambahkan [`Rule`](../rule/) baru. |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | Menambahkan symbolizer yang akan diterapkan pada fitur yang tidak cocok dengan aturan penyaringan apa pun. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | Mengembalikan enumerator yang mengiterasi melalui aturan. |

### Lihat Juga

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)



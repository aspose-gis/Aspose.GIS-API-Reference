---
title: "Kelas Rule"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Rendering.Symbolizers.Rule. Aturan yang didefinisikan pengguna untuk RuleBasedSymbolizer"
type: docs
weight: 4370
url: /id/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

Aturan yang didefinisikan pengguna untuk [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Menentukan apakah \"filter-rule\" harus menerapkan simbolizer pada fitur. Jika mengembalikan `true` simbolizer akan digunakan; jika tidak, fitur akan dilewati. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Mendapatkan nilai yang menunjukkan apakah aturan ini adalah "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Mendapatkan nilai yang menunjukkan apakah aturan ini adalah "filter-rule". |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Simbolizer yang diterapkan pada fitur. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Membuat aturan baru yang menerapkan simbolizer pada fitur setiap kali tidak cocok dengan aturan filter apa pun. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Membuat aturan baru yang menerapkan simbolizer pada fitur setiap kali melewati filter. |

### Lihat Juga

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)



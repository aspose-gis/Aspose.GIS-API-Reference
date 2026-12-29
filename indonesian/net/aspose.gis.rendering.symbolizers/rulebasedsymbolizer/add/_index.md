---
title: "RuleBasedSymbolizer.Add"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode RuleBasedSymbolizer. Menambahkan Rule baru"
type: docs
weight: 40
url: /id/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Menambahkan [`Rule`](../../rule/) baru.

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| filter | Func`2 | Menentukan kapan simbolizer harus diterapkan pada sebuah fitur. |
| symbolizer | VectorSymbolizer | Simbolizer untuk diterapkan pada sebuah fitur ketika *filter* mengembalikan true. |

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Menambahkan sebuah aturan.

```csharp
public void Add(Rule rule)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| aturan | Rule | Aturan untuk ditambahkan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |

### Lihat Juga

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)



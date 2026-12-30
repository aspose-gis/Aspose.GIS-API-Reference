---
title: "Feature.GetValue"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Hämtar värdet för ett attribut"
type: docs
weight: 30
url: /sv/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Hämtar värdet på ett attribut.

```csharp
public object GetValue(string attributeName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| attributeName | String | Namnet på attributet. |

### Returvärde

Värde för attributet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Attributnamnet är `null`. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| InvalidOperationException | Attributet är inte låst. |
| InvalidOperationException | Värdet för detta attribut är inte satt för denna funktion. |

## Anmärkningar

Om lagret inte kräver att dess funktioner har värden för alla attribut som definierats för lagret, kan denna metod misslyckas med InvalidOperationException när ett saknat värde begärs. När du arbetar med sådana lager, överväg att använda [`GetValueOrDefault`](../getvalueordefault/).

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Hämtar värdet på ett attribut.

```csharp
public T GetValue<T>(string attributeName)
```

| Parameter | Beskrivning |
| --- | --- |
| T | Önskad typ för värdet. |
| attributeName | Namnet på attributet. |

### Returvärde

Värde för attributet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Attributnamnet är `null`. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| InvalidOperationException | Attributet är inte låst. |
| InvalidOperationException | Värdet för detta attribut är inte satt för denna funktion. |
| InvalidCastException | Den begärda typen implementerar inte IConvertible. |
| InvalidCastException | Värdet för attributet är `null`, men den begärda typen är en värdetyp. |
| FormatException | Konverteringen misslyckades eftersom värdet har fel format. |
| OverflowException | Konverteringen misslyckades på grund av overflow. |

## Anmärkningar

Denna metod konverterar värdet automatiskt till den typ som begärs i den generiska typparametern. Om lagret inte kräver att dess funktioner har värden för alla attribut som definierats för lagret, kan denna metod misslyckas med InvalidOperationException när ett saknat värde begärs. När du arbetar med sådana lager, överväg att använda [`GetValueOrDefault`](../getvalueordefault/).

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



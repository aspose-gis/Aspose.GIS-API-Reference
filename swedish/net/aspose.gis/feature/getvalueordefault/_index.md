---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Hämtar värdet för ett attribut eller DefaultValue om värdet inte är satt eller är null"
type: docs
weight: 40
url: /sv/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Hämtar värdet för ett attribut, eller [`DefaultValue`](../../featureattribute/defaultvalue/) om värdet inte är satt eller `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

Denna metod konverterar värdet automatiskt till den typ som begärs i den generiska typparametern.

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Hämtar värdet för ett attribut, eller [`DefaultValue`](../../featureattribute/defaultvalue/) om värdet inte är satt eller `null`.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| attributeName | String | Namnet på attributet. |
| defaultValue | Object | Värdet att returnera om attributvärdet saknas. Standardvärdet är `null`. |

### Returvärde

Värde för attributet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Attributnamnet är `null`. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| InvalidOperationException | Attributet är inte låst. |
| InvalidOperationException | Värdet för detta attribut är inte satt för denna funktion. |

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Hämtar värdet för ett attribut, eller [`DefaultValue`](../../featureattribute/defaultvalue/) om värdet inte är satt eller `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Parameter | Beskrivning |
| --- | --- |
| T | Önskad typ för värdet. |
| attributeName | Namnet på attributet. |
| defaultValue | Värdet att returnera om attributvärdet saknas. |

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

Denna metod konverterar värdet automatiskt till den typ som begärs i den generiska typparametern.

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



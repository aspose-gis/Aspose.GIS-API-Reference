---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer metod. Konvertera ett lager till ett annat format"
type: docs
weight: 220
url: /sv/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Konvertera ett lager till ett annat format.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sourcePath | String | Sökväg till lagret som ska konverteras. |
| sourceDriver | FileDriver | Formatdrivrutinen för källagret. |
| destinationPath | String | Sökväg till lagret som kommer att skapas som resultat av konverteringen. |
| destinationDriver | FileDriver | Formatdrivrutinen för destinationslagret. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Någon av sökvägarna är `null`. |

### Se även

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Konvertera ett lager till ett annat format.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sourcePath | AbstractPath | Sökväg till lagret som ska konverteras. |
| sourceDriver | FileDriver | Formatdrivrutinen för källagret. |
| destinationPath | AbstractPath | Sökväg till lagret som kommer att skapas som resultat av konverteringen. |
| destinationDriver | FileDriver | Formatdrivrutinen för destinationslagret. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Någon av sökvägarna är `null`. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Konvertera ett lager till ett annat format.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sourcePath | String | Sökväg till lagret som ska konverteras. |
| sourceDriver | FileDriver | Formatdrivrutinen för källagret. |
| destinationPath | String | Sökväg till lagret som kommer att skapas som resultat av konverteringen. |
| destinationDriver | FileDriver | Formatdrivrutinen för destinationslagret. |
| alternativ | ConversionOptions | Alternativ för konverteringsproceduren. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Någon av sökvägarna är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet som anges i *options* stöds inte av *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformation av geometrin för funktionerna från källans rumsliga referenssystem till målens rumsliga referenssystem misslyckades. |

### Se även

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Konvertera ett lager till ett annat format.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sourcePath | AbstractPath | Sökväg till lagret som ska konverteras. |
| sourceDriver | FileDriver | Formatdrivrutinen för källagret. |
| destinationPath | AbstractPath | Sökväg till lagret som kommer att skapas som resultat av konverteringen. |
| destinationDriver | FileDriver | Formatdrivrutinen för destinationslagret. |
| alternativ | ConversionOptions | Alternativ för konverteringsproceduren. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Någon av sökvägarna är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet som anges i *options* stöds inte av *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformation av geometrin för funktionerna från källans rumsliga referenssystem till målens rumsliga referenssystem misslyckades. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer-methode. Converteer een laag naar een ander formaat."
type: docs
weight: 220
url: /nl/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Converteer een laag naar een ander formaat.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | Pad naar de laag die zal worden geconverteerd. |
| sourceDriver | FileDriver | De formatdriver voor de bronlaag. |
| destinationPath | String | Pad naar de laag die zal worden aangemaakt als resultaat van de conversie. |
| destinationDriver | FileDriver | De formatdriver voor de bestemmingslaag. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Een van de paden is `null`. |

### Zie ook

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Converteer een laag naar een ander formaat.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | AbstractPath | Pad naar de laag die zal worden geconverteerd. |
| sourceDriver | FileDriver | De formatdriver voor de bronlaag. |
| destinationPath | AbstractPath | Pad naar de laag die zal worden aangemaakt als resultaat van de conversie. |
| destinationDriver | FileDriver | De formatdriver voor de bestemmingslaag. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Een van de paden is `null`. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Converteer een laag naar een ander formaat.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | Pad naar de laag die zal worden geconverteerd. |
| sourceDriver | FileDriver | De formatdriver voor de bronlaag. |
| destinationPath | String | Pad naar de laag die zal worden aangemaakt als resultaat van de conversie. |
| destinationDriver | FileDriver | De formatdriver voor de bestemmingslaag. |
| opties | ConversionOptions | Opties voor de conversieprocedure. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Een van de paden is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Het ruimtelijk referentiesysteem gespecificeerd in *options* wordt niet ondersteund door *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformatie van de geometrie van features van het bron-ruimtelijk referentiesysteem naar het doel-ruimtelijk referentiesysteem is mislukt. |

### Zie ook

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Converteer een laag naar een ander formaat.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | AbstractPath | Pad naar de laag die zal worden geconverteerd. |
| sourceDriver | FileDriver | De formatdriver voor de bronlaag. |
| destinationPath | AbstractPath | Pad naar de laag die zal worden aangemaakt als resultaat van de conversie. |
| destinationDriver | FileDriver | De formatdriver voor de bestemmingslaag. |
| opties | ConversionOptions | Opties voor de conversieprocedure. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Een van de paden is `null`. |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Het ruimtelijk referentiesysteem gespecificeerd in *options* wordt niet ondersteund door *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformatie van de geometrie van features van het bron-ruimtelijk referentiesysteem naar het doel-ruimtelijk referentiesysteem is mislukt. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



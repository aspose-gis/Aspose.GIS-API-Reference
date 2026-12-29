---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FeaturesSequence-methode. Slaat de features-reeks op naar een laag"
type: docs
weight: 50
url: /nl/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Slaat de features-reeks op in de laag.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| destinationPath | String | Pad naar de uitvoerlaag. |
| destinationDriver | FileDriver | De formatdriver voor de uitvoerlaag. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Elk argument is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformatie van de geometrie van features van het bron-ruimtelijk referentiesysteem naar het doel-ruimtelijk referentiesysteem is mislukt. |

### Zie ook

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Slaat de features-reeks op in de laag.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| destinationPath | AbstractPath | Pad naar de uitvoerlaag. |
| destinationDriver | FileDriver | De formatdriver voor de uitvoerlaag. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformatie van de geometrie van features van het bron-ruimtelijk referentiesysteem naar het doel-ruimtelijk referentiesysteem is mislukt. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Slaat de features-reeks op in de laag.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| destinationPath | String | Pad naar de uitvoerlaag. |
| destinationDriver | FileDriver | De formatdriver voor de uitvoerlaag. |
| opties | SavingOptions | Opties voor de opslaanprocedure. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformatie van de geometrie van features van het bron-ruimtelijk referentiesysteem naar het doel-ruimtelijk referentiesysteem is mislukt. |
| NotSupportedException | Het ruimtelijk referentiesysteem gespecificeerd in *options* wordt niet ondersteund door *destinationDriver*. |

### Zie ook

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Slaat de features-reeks op in de laag.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| destinationPath | AbstractPath | Pad naar de uitvoerlaag. |
| destinationDriver | FileDriver | De formatdriver voor de uitvoerlaag. |
| opties | SavingOptions | Opties voor de opslaanprocedure. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [GisException](../../gisexception/) | Fout bij het lezen of schrijven van de feature naar/van het bestand. |
| IOException | Er is een I/O-fout opgetreden. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformatie van de geometrie van features van het bron-ruimtelijk referentiesysteem naar het doel-ruimtelijk referentiesysteem is mislukt. |
| NotSupportedException | Het ruimtelijk referentiesysteem gespecificeerd in *options* wordt niet ondersteund door *destinationDriver*. |

### Zie ook

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)



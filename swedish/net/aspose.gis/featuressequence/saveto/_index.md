---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS för .NET API-referens"
description: "FeaturesSequence-metod. Sparar funktionssekvens till lager"
type: docs
weight: 50
url: /sv/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Sparar sekvensen av objekt till lagret.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| destinationPath | String | Sökväg till utdata-lagret. |
| destinationDriver | FileDriver | Formatdrivrutin för utdata-lagret. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Alla argument är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformation av geometrin för funktionerna från källans rumsliga referenssystem till målens rumsliga referenssystem misslyckades. |

### Se även

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Sparar sekvensen av objekt till lagret.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| destinationPath | AbstractPath | Sökväg till utdata-lagret. |
| destinationDriver | FileDriver | Formatdrivrutin för utdata-lagret. |

### Undantag

| undantag | villkor |
| --- | --- |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformation av geometrin för funktionerna från källans rumsliga referenssystem till målens rumsliga referenssystem misslyckades. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Sparar sekvensen av objekt till lagret.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| destinationPath | String | Sökväg till utdata-lagret. |
| destinationDriver | FileDriver | Formatdrivrutin för utdata-lagret. |
| alternativ | SavingOptions | Alternativ för sparningsproceduren. |

### Undantag

| undantag | villkor |
| --- | --- |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformation av geometrin för funktionerna från källans rumsliga referenssystem till målens rumsliga referenssystem misslyckades. |
| NotSupportedException | Det rumsliga referenssystemet som anges i *options* stöds inte av *destinationDriver*. |

### Se även

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Sparar sekvensen av objekt till lagret.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| destinationPath | AbstractPath | Sökväg till utdata-lagret. |
| destinationDriver | FileDriver | Formatdrivrutin för utdata-lagret. |
| alternativ | SavingOptions | Alternativ för sparningsproceduren. |

### Undantag

| undantag | villkor |
| --- | --- |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformation av geometrin för funktionerna från källans rumsliga referenssystem till målens rumsliga referenssystem misslyckades. |
| NotSupportedException | Det rumsliga referenssystemet som anges i *options* stöds inte av *destinationDriver*. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)



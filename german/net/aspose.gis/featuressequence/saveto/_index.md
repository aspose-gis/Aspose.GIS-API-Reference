---
title: "FeaturesSequence.SaveTo"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FeaturesSequence-Methode. Speichert die Feature-Sequenz in einer Ebene"
type: docs
weight: 50
url: /de/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Speichert die Feature‑Sequenz in der Ebene.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| destinationPath | String | Pfad zur Ausgabeschicht. |
| destinationDriver | FileDriver | Der Formattreiber für die Ausgabeschicht. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ein Argument ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Die Transformation der Geometrie von Features vom Quell-Räumlichen Bezugssystem zum Ziel-Räumlichen Bezugssystem ist fehlgeschlagen. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Speichert die Feature‑Sequenz in der Ebene.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| destinationPath | AbstractPath | Pfad zur Ausgabeschicht. |
| destinationDriver | FileDriver | Der Formattreiber für die Ausgabeschicht. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Die Transformation der Geometrie von Features vom Quell-Räumlichen Bezugssystem zum Ziel-Räumlichen Bezugssystem ist fehlgeschlagen. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Speichert die Feature‑Sequenz in der Ebene.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| destinationPath | String | Pfad zur Ausgabeschicht. |
| destinationDriver | FileDriver | Der Formattreiber für die Ausgabeschicht. |
| Optionen | SavingOptions | Optionen für den Speicherungsprozess. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Die Transformation der Geometrie von Features vom Quell-Räumlichen Bezugssystem zum Ziel-Räumlichen Bezugssystem ist fehlgeschlagen. |
| NotSupportedException | Das im *options* angegebene räumliche Bezugssystem wird von *destinationDriver* nicht unterstützt. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Speichert die Feature‑Sequenz in der Ebene.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| destinationPath | AbstractPath | Pfad zur Ausgabeschicht. |
| destinationDriver | FileDriver | Der Formattreiber für die Ausgabeschicht. |
| Optionen | SavingOptions | Optionen für den Speicherungsprozess. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Die Transformation der Geometrie von Features vom Quell-Räumlichen Bezugssystem zum Ziel-Räumlichen Bezugssystem ist fehlgeschlagen. |
| NotSupportedException | Das im *options* angegebene räumliche Bezugssystem wird von *destinationDriver* nicht unterstützt. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)



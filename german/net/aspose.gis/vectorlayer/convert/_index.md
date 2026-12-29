---
title: "VectorLayer.Convert"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Methode. Konvertiert einen Layer in ein anderes Format."
type: docs
weight: 220
url: /de/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Konvertiert eine Ebene in ein anderes Format.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | String | Pfad zu dem Layer, der konvertiert wird. |
| sourceDriver | FileDriver | Der Format-Treiber für den Quell-Layer. |
| destinationPath | String | Pfad zu dem Layer, der als Ergebnis der Konvertierung erstellt wird. |
| destinationDriver | FileDriver | Der Format-Treiber für den Ziel-Layer. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Einer der Pfade ist `null`. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Konvertiert eine Ebene in ein anderes Format.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | AbstractPath | Pfad zu dem Layer, der konvertiert wird. |
| sourceDriver | FileDriver | Der Format-Treiber für den Quell-Layer. |
| destinationPath | AbstractPath | Pfad zu dem Layer, der als Ergebnis der Konvertierung erstellt wird. |
| destinationDriver | FileDriver | Der Format-Treiber für den Ziel-Layer. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Einer der Pfade ist `null`. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Konvertiert eine Ebene in ein anderes Format.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | String | Pfad zu dem Layer, der konvertiert wird. |
| sourceDriver | FileDriver | Der Format-Treiber für den Quell-Layer. |
| destinationPath | String | Pfad zu dem Layer, der als Ergebnis der Konvertierung erstellt wird. |
| destinationDriver | FileDriver | Der Format-Treiber für den Ziel-Layer. |
| Optionen | ConversionOptions | Optionen für das Konvertierungsverfahren. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Einer der Pfade ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Das im *options* angegebene räumliche Bezugssystem wird von *destinationDriver* nicht unterstützt. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Die Transformation der Geometrie von Features vom Quell-Räumlichen Bezugssystem zum Ziel-Räumlichen Bezugssystem ist fehlgeschlagen. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Konvertiert eine Ebene in ein anderes Format.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | AbstractPath | Pfad zu dem Layer, der konvertiert wird. |
| sourceDriver | FileDriver | Der Format-Treiber für den Quell-Layer. |
| destinationPath | AbstractPath | Pfad zu dem Layer, der als Ergebnis der Konvertierung erstellt wird. |
| destinationDriver | FileDriver | Der Format-Treiber für den Ziel-Layer. |
| Optionen | ConversionOptions | Optionen für das Konvertierungsverfahren. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Einer der Pfade ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Das im *options* angegebene räumliche Bezugssystem wird von *destinationDriver* nicht unterstützt. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Die Transformation der Geometrie von Features vom Quell-Räumlichen Bezugssystem zum Ziel-Räumlichen Bezugssystem ist fehlgeschlagen. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



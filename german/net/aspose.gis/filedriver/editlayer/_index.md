---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileDriver-Methode. Öffnet eine Ebene zur Bearbeitung"
type: docs
weight: 70
url: /de/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Öffnet eine Ebene zum Bearbeiten.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Öffnet eine Ebene zum Bearbeiten.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Datei. |
| NotSupportedException | Treiber kann Ebenen nicht bearbeiten. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

## Bemerkungen

Der Treiber erstellt eine innere Ebene mit allen Features. Aber wir haben die Möglichkeit, Festplattenspeicher anstelle von RAM zu verwenden. Es gibt Treiber für eine optimiertere Ressourcennutzung (siehe die spezifische Treiber-Dokumentation). Außerdem kann der Treiber eine Ebene bearbeiten, wenn er die Ebenen erstellen und öffnen kann.

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



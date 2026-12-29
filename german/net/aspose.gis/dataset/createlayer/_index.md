---
title: "Dataset.CreateLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Dataset-Methode. Erstellt eine neue Vektor-Ebene und öffnet sie zum Anhängen"
type: docs
weight: 70
url: /de/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Erstellt einen neuen Vektorlayer und öffnet ihn zum Anhängen.

```csharp
public virtual VectorLayer CreateLayer()
```

### Rückgabewert

Ein [`VectorLayer`](../../vectorlayer/) zum Schreiben geöffnet.

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Erstellt einen neuen Vektorlayer und öffnet ihn zum Anhängen.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem der neuen Ebene. |

### Rückgabewert

Ein [`VectorLayer`](../../vectorlayer/) zum Schreiben geöffnet.

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Erstellt einen neuen Vektorlayer und öffnet ihn zum Anhängen.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Optionen | DriverOptions | Optionen öffnen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem der neuen Ebene. |

### Rückgabewert

Ein [`VectorLayer`](../../vectorlayer/) zum Schreiben geöffnet.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotSupportedException | Das Erstellen von Ebenen wird für diesen Datensatz nicht unterstützt. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [GisException](../../gisexception/) | Fehler beim Erstellen der Ebene. |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Erstellt einen neuen Vektorlayer mit dem angegebenen Namen und öffnet ihn zum Anhängen.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name der Ebene. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem der neuen Ebene. |

### Rückgabewert

Ein [`VectorLayer`](../../vectorlayer/) zum Schreiben geöffnet.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotSupportedException | Das Erstellen von Ebenen wird für diesen Datensatz nicht unterstützt. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [GisException](../../gisexception/) | Fehler beim Erstellen der Ebene. |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Erstellt einen neuen Vektorlayer mit dem angegebenen Namen und öffnet ihn zum Anhängen.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name der Ebene. |
| Optionen | DriverOptions | Optionen öffnen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem der neuen Ebene. |

### Rückgabewert

Ein [`VectorLayer`](../../vectorlayer/) zum Schreiben geöffnet.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotSupportedException | Das Erstellen von Ebenen wird für diesen Datensatz nicht unterstützt. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [GisException](../../gisexception/) | Fehler beim Erstellen der Ebene. |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)



---
title: "VectorLayer.Create"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Methode. Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features."
type: docs
weight: 10
url: /de/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Treiber | FileDriver | Zu verwendender Treiber. |

### Rückgabewert

Eine schreibgeschützte Ebene.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Treiber | FileDriver | Zu verwendender Treiber. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine schreibgeschützte Ebene.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Treiber | FileDriver | Zu verwendender Treiber. |

### Rückgabewert

Eine schreibgeschützte Ebene.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Treiber | FileDriver | Zu verwendender Treiber. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine schreibgeschützte Ebene.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Treiber | FileDriver | Zu verwendender Treiber. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Das räumliche Bezugssystem wird vom Treiber nicht unterstützt. Verwenden Sie [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/), um zu prüfen, ob das räumliche Bezugssystem unterstützt wird. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Treiber | FileDriver | Zu verwendender Treiber. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Das räumliche Bezugssystem wird vom Treiber nicht unterstützt. Verwenden Sie [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/), um zu prüfen, ob das räumliche Bezugssystem unterstützt wird. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Treiber | FileDriver | Zu verwendender Treiber. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Das räumliche Bezugssystem wird vom Treiber nicht unterstützt. Verwenden Sie [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/), um zu prüfen, ob das räumliche Bezugssystem unterstützt wird. |

### Siehe auch

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Treiber | FileDriver | Zu verwendender Treiber. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Lesen oder Schreiben des Features aus/in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Das räumliche Bezugssystem wird vom Treiber nicht unterstützt. Verwenden Sie [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/), um zu prüfen, ob das räumliche Bezugssystem unterstützt wird. |

### Siehe auch

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



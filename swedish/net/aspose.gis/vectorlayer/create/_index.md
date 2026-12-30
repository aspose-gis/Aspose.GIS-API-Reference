---
title: "VectorLayer.Create"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer-metod. Skapar lagret och öppnar det för att lägga till nya features"
type: docs
weight: 10
url: /sv/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Skapar lagret och öppnar det för att lägga till nya funktioner.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| drivrutin | FileDriver | Drivrutin att använda. |

### Returvärde

Ett skrivskyddat lager.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Skapar lagret och öppnar det för att lägga till nya funktioner.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| drivrutin | FileDriver | Drivrutin att använda. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

Ett skrivskyddat lager.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Skapar lagret och öppnar det för att lägga till nya funktioner.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| drivrutin | FileDriver | Drivrutin att använda. |

### Returvärde

Ett skrivskyddat lager.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Skapar lagret och öppnar det för att lägga till nya funktioner.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| drivrutin | FileDriver | Drivrutin att använda. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

Ett skrivskyddat lager.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid skrivning av objektet till filen. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Skapar lagret och öppnar det för tillägg.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| drivrutin | FileDriver | Drivrutin att använda. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet stöds inte av drivrutinen. Använd [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) för att kontrollera om det rumsliga referenssystemet stöds. |

### Se även

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Skapar lagret och öppnar det för tillägg.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| drivrutin | FileDriver | Drivrutin att använda. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet stöds inte av drivrutinen. Använd [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) för att kontrollera om det rumsliga referenssystemet stöds. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Skapar lagret och öppnar det för tillägg.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| drivrutin | FileDriver | Drivrutin att använda. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet stöds inte av drivrutinen. Använd [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) för att kontrollera om det rumsliga referenssystemet stöds. |

### Se även

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Skapar lagret och öppnar det för tillägg.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| drivrutin | FileDriver | Drivrutin att använda. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| [GisException](../../gisexception/) | Fel vid läsning eller skrivning av funktionen till/från filen. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Det rumsliga referenssystemet stöds inte av drivrutinen. Använd [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) för att kontrollera om det rumsliga referenssystemet stöds. |

### Se även

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



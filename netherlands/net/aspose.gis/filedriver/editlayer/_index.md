---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileDriver-methode. Opent een laag voor bewerking"
type: docs
weight: 70
url: /nl/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Opent een laag voor bewerking.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit het bestand. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Opent een laag voor bewerking.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit het bestand. |
| NotSupportedException | Driver kan lagen niet bewerken. |
| IOException | Er is een I/O-fout opgetreden. |

## Opmerkingen

De driver maakt een interne laag met alle features aan. Maar we hebben de mogelijkheid om schijfruimte in plaats van RAM te gebruiken. Er zijn drivers voor een meer optimale benutting van bronnen (zie de specifieke driverdocumentatie). Ook kan de driver een laag bewerken als hij de lagen kan aanmaken en openen.

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



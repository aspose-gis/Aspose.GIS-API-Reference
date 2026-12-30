---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileDriver-metod. Öppnar ett lager för redigering"
type: docs
weight: 70
url: /sv/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Öppnar ett lager för redigering.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning av objektet från filen. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Öppnar ett lager för redigering.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning av objektet från filen. |
| NotSupportedException | Drivrutin kan inte redigera lager. |
| IOException | Ett I/O‑fel inträffade. |

## Anmärkningar

Drivrutinen skapar ett internt lager med alla objekt. Men vi har möjlighet att använda diskutrymme istället för RAM. Det finns drivrutiner för mer optimal resursanvändning (se den specifika drivrutinsdokumentationen). Dessutom kan drivrutinen redigera ett lager om den kan skapa och öppna lagren.

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



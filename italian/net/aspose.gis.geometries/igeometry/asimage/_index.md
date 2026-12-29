---
title: "IGeometry.AsImage"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometry. Esporta questa geometria in una rappresentazione immagine"
type: docs
weight: 110
url: /it/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Esporta questa geometria in una rappresentazione immagine.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| outputPath | AbstractPath | Percorso dell'immagine di output. |
| width | Misurazione | Larghezza della mappa. |
| height | Misurazione | Altezza della mappa. |
| renderer | Renderer | Renderer da utilizzare. |
| symbolizer | VectorSymbolizer | Un symbolizer da utilizzare per il rendering. Se `null`, viene utilizzato il symbolizer predefinito. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Qualsiasi argomento `null`. |
| IOException | Si è verificato un errore di I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Errore durante l'elaborazione o la lettura dei dati GIS. |
| ArgumentException | L'unità di larghezza o altezza è !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | La larghezza o l'altezza è negativa o zero. |

### Vedi anche

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Esporta questa geometria in una rappresentazione immagine.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| outputPath | String | Percorso dell'immagine di output. |
| width | Misurazione | Larghezza della mappa. |
| height | Misurazione | Altezza della mappa. |
| renderer | Renderer | Renderer da utilizzare. |
| symbolizer | VectorSymbolizer | Un symbolizer da utilizzare per il rendering. Se `null`, viene utilizzato il symbolizer predefinito. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Qualsiasi argomento `null`. |
| IOException | Si è verificato un errore di I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Errore durante l'elaborazione o la lettura dei dati GIS. |
| ArgumentException | L'unità di larghezza o altezza è !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | La larghezza o l'altezza è negativa o zero. |

### Vedi anche

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Esporta questa geometria in una rappresentazione immagine.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| width | Misurazione | Larghezza della mappa. |
| height | Misurazione | Altezza della mappa. |
| renderer | Renderer | Renderer da utilizzare. |
| symbolizer | VectorSymbolizer | Un symbolizer da utilizzare per il rendering. Se `null`, viene utilizzato il symbolizer predefinito. |

### Valore di ritorno

L'immagine come stream

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Qualsiasi argomento `null`. |
| IOException | Si è verificato un errore di I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Errore durante l'elaborazione o la lettura dei dati GIS. |
| ArgumentException | L'unità di larghezza o altezza è !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | La larghezza o l'altezza è negativa o zero. |

### Vedi anche

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



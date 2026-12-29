---
title: "MapInfoInterchangeDriver.CreateLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo MapInfoInterchangeDriver. Crea un layer e lo apre per aggiungere nuove feature"
type: docs
weight: 40
url: /it/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangedriver/createlayer/
---
## CreateLayer(string, MapInfoInterchangeOptions) {#createlayer_7}

Crea un layer e lo apre per aggiungere nuove feature.

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | MapInfoInterchangeOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il layer esiste già. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Crea un layer e lo apre per aggiungere nuove feature.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il layer esiste già. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, MapInfoInterchangeOptions, SpatialReferenceSystem) {#createlayer_8}

Crea un layer e lo apre per aggiungere nuove feature.

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | MapInfoInterchangeOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il layer esiste già. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)



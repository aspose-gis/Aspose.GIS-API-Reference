---
title: "ShapefileDriver.EditLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo ShapefileDriver. Apre un livello per la modifica"
type: docs
weight: 50
url: /it/net/aspose.gis.formats.shapefile/shapefiledriver/editlayer/
---
## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Apre un layer per la modifica.

```csharp
public override VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Errore nella lettura della feature dal file. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(string, ShapefileOptions) {#editlayer_3}

Apre un layer per la modifica.

```csharp
public VectorLayer EditLayer(string path, ShapefileOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | ShapefileOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, ShapefileOptions) {#editlayer_1}

Apre un layer per la modifica.

```csharp
public VectorLayer EditLayer(AbstractPath path, ShapefileOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | ShapefileOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)



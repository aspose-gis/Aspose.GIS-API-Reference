---
title: "InMemoryDriver.CreateLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método InMemoryDriver. Crea una capa y la abre para agregar nuevas características."
type: docs
weight: 40
url: /es/net/aspose.gis.formats.inmemory/inmemorydriver/createlayer/
---
## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | DriverOptions | Opciones específicas del controlador. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(FeaturesSequence) {#createlayer_5}

Crea una capa a partir de una secuencia de entidades y la abre para agregar nuevas entidades.

```csharp
public VectorLayer CreateLayer(FeaturesSequence featuresSequence)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Secuencia de características. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_6}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer() {#createlayer}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer()
```

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)



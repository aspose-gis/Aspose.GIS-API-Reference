---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad MarkerCluster. Una devolución de llamada que se utiliza para configurar este simbolizador antes de renderizar el centro del clúster"
type: docs
weight: 20
url: /es/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

Una devolución de llamada que se usa para configurar este simbolizador antes de renderizar el centro del clúster.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## Observaciones

Esta devolución de llamada se invoca antes de renderizar cada centro de clúster. Acepta una entidad que está a punto de renderizarse y una copia de este simbolizador. Al cambiar las propiedades de la copia, es posible actualizar el comportamiento del simbolizador según los atributos de las entidades.

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)



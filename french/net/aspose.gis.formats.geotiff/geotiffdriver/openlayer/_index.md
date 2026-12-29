---
title: "GeoTiffDriver.OpenLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "GeoTiffDriver méthode. Ouvre la couche en lecture"
type: docs
weight: 20
url: /fr/net/aspose.gis.formats.geotiff/geotiffdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Ouvre la couche en lecture.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | RasterDriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les couches raster (voir [`CanOpenLayers`](../canopenlayers/)). |

### Voir aussi

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, GeoTiffOptions) {#openlayer_4}

Ouvre une couche en lecture.

```csharp
public RasterLayer OpenLayer(string path, GeoTiffOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| options | GeoTiffOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Voir aussi

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, GeoTiffOptions) {#openlayer_1}

Ouvre une couche en lecture.

```csharp
public RasterLayer OpenLayer(AbstractPath path, GeoTiffOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | GeoTiffOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Voir aussi

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)



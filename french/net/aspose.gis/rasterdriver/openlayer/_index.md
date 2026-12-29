---
title: "RasterDriver.OpenLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "RasterDriver method. Ouvre la couche en lecture"
type: docs
weight: 20
url: /fr/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

Ouvre la couche en lecture.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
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
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

Ouvre la couche en lecture.

```csharp
public RasterLayer OpenLayer(string path)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |

### Valeur de retour

Une instance de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les couches raster (voir [`CanOpenLayers`](../canopenlayers/)). |

### Voir aussi

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Ouvre la couche en lecture.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |

### Valeur de retour

Une instance de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les couches raster (voir [`CanOpenLayers`](../canopenlayers/)). |

### Voir aussi

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

Ouvre la couche en lecture.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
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
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)



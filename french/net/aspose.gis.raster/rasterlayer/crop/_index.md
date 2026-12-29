---
title: "RasterLayer.Crop"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode RasterLayer. Découpe la couche raster en utilisant une forme géométrique et un masque de bande."
type: docs
weight: 110
url: /fr/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Recadre la couche raster en utilisant une forme géométrique (et un masque de bande).

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| géométrie | IGeometry | La géométrie représente la forme. |
| masques | Double[] | Masque pour la couche découpée. |

### Valeur de retour

La couche raster recadrée. Si aucune intersection n'est trouvée, renvoie `null`.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument ne peut pas être nul. Nom du paramètre : geometry. |
| NotSupportedException | L'argument ne peut pas être différent d'un polygone ou d'une surface. Nom du paramètre : geometry. |
| InvalidOperationException | La couche d'origine ne peut pas être un autre CropRasterLayer. |
| [GisException](../../../aspose.gis/gisexception/) | Erreur lors du recadrage de la couche. |

### Voir aussi

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Recadre la couche raster en utilisant un masque de bande).

```csharp
public RasterLayer Crop(double[] masks)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| masques | Double[] | Masque pour la couche découpée. |

### Valeur de retour

La couche raster recadrée. Si aucune intersection n'est trouvée, renvoie `null`.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException |  |

### Voir aussi

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)



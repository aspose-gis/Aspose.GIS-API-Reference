---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "RasterLayer-methode. Snijdt de rasterlaag bij met behulp van een vorm en een bandmasker"
type: docs
weight: 110
url: /nl/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Snijdt de rasterlaag bij met behulp van een vorm (en bandmasker).

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| geometrie | IGeometry | Geometrie vertegenwoordigt de vorm. |
| maskers | Double[] | Masker voor bijsnijdende laag |

### Retourwaarde

De bijgesneden rasterlaag. Als er geen kruisingen worden gevonden, wordt `null` geretourneerd.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument mag niet null zijn. Parameternaam: geometry. |
| NotSupportedException | Argument mag niet verschillen van polygon of oppervlak. Parameternaam: geometry. |
| InvalidOperationException | Originele laag mag geen andere CropRasterLayer zijn. |
| [GisException](../../../aspose.gis/gisexception/) | Fout bij het bijsnijden van de laag. |

### Zie ook

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Snijdt de rasterlaag bij met behulp van een bandmasker).

```csharp
public RasterLayer Crop(double[] masks)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| maskers | Double[] | Masker voor bijsnijdende laag |

### Retourwaarde

De bijgesneden rasterlaag. Als er geen kruisingen worden gevonden, wordt `null` geretourneerd.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException |  |

### Zie ook

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)



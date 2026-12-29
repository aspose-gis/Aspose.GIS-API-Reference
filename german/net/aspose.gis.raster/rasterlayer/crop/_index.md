---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "RasterLayer-Methode. Beschneidet das Rasterlayer mithilfe einer Form und einer Bandmaske"
type: docs
weight: 110
url: /de/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Schneidet die Rasterebene mit einer Form (und Bandmaske) zu.

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Geometrie | IGeometry | Geometrie stellt die Form dar. |
| Masken | Double[] | Maske für das Crop‑Layer |

### Rückgabewert

Das zugeschnittene Rasterlayer. Wenn keine Schnittpunkte gefunden werden, wird `null` zurückgegeben.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument darf nicht null sein. Parametername: geometry. |
| NotSupportedException | Argument darf nicht von Polygon oder Oberfläche abweichen. Parametername: geometry. |
| InvalidOperationException | Das Originallayer darf kein weiteres CropRasterLayer sein. |
| [GisException](../../../aspose.gis/gisexception/) | Fehler beim Zuschneiden der Ebene. |

### Siehe auch

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Schneidet die Rasterebene mit einer Bandmaske zu).

```csharp
public RasterLayer Crop(double[] masks)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Masken | Double[] | Maske für das Crop‑Layer |

### Rückgabewert

Das zugeschnittene Rasterlayer. Wenn keine Schnittpunkte gefunden werden, wird `null` zurückgegeben.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException |  |

### Siehe auch

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)



---
title: "RasterLayer Klasse"
type: docs
weight: 70
url: /de/python-net/aspose.gis.raster/rasterlayer/
---

**Summary:** Represents a raster layer.

**Module:** [aspose.gis.raster](/psd/python-net/aspose.gis.raster/)

**Full Name:** aspose.gis.raster.RasterLayer

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Beschreibung** |
| :- | :- | :- | :- |
| band_count | int | r | Liefert die Anzahl der Bänder im Rasterlayer. |
| bounds | [RasterRect](/psd/python-net/aspose.gis.raster/rasterrect) | r | Liefert die Rastergrenzen. |
| cell_size | [IRasterCellSize](/psd/python-net/aspose.gis.raster/irastercellsize) | r | Liefert die Zell- oder Pixelgröße des Rasters. |
| driver | [Driver](/psd/python-net/aspose.gis/driver) | r | Liefert den [RasterLayer.driver](/psd/python-net/aspose.gis.raster/rasterlayer/), der diese Ebene instanziiert hat. |
| Höhe | int | r | Liefert die Höhe des Rasters in Pixeln. Außerdem ist sie als Zeilenanzahl bekannt. |
| no_data_values | [IRasterValues](/psd/python-net/aspose.gis.raster/irastervalues) | r | Liefert die Werte, die den Hintergrund oder 'keine Daten' des Rasters darstellen. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r | Liefert ein räumliches Referenzsystem des Rasters.<br/>            Kann <see langword="null" /> sein, wenn es unbekannt ist. |
| upper_left_x | double | r | Liefert die x-Koordinate der oberen linken Ecke des Rasters. |
| upper_left_y | double | r | Liefert die y-Koordinate der oberen linken Ecke des Rasters. |
| Breite | int | r | Liefert die Breite des Rasters in Pixeln. Außerdem ist sie als Spaltenanzahl bekannt. |
## **Methods**
| **Name** | **Beschreibung** |
| :- | :- |
| [crop(geometry, masks)](#crop_geometry_masks_1) | Schneidet das Rasterlayer mit einer Form (und Bandmaske) zu. |
| [crop(masks)](#crop_masks_2) | Schneidet das Rasterlayer mit einer Bandmaske zu). |
| [get_band(index)](#get_band_index_3) | Liefert ein Band anhand des angegebenen Index. |
| [get_extent()](#get_extent__4) | Berechnet den räumlichen Umfang dieses Layers. |
| [get_spatial_point(cell_x, cell_y)](#get_spatial_point_cell_x_cell_y_5) | Konvertiert die angegebene Spalte und Zeile in die räumliche Koordinate. |
| [get_statistics(band_index, exclude_nodata_value)](#get_statistics_band_index_exclude_nodata_value_6) | Berechnet zusammenfassende Statistiken bestehend aus Anzahl, Summe, Mittelwert, Minimum, Maximum. |
| [get_values(cell_x, cell_y)](#get_values_cell_x_cell_y_7) | Liest die Werte in der angegebenen Zelle. |
| [get_values_dump(rect)](#get_values_dump_rect_8) | Liest die Werte im angegebenen Block als eindimensionales Array. |
| [warp(options)](#warp_options_9) | Verzerrt das Rasterlayer zu einem anderen. |


### Method: crop(geometry, masks) {#crop_geometry_masks_1}


```
 crop(geometry, masks) 
```

Schneidet das Rasterlayer mit einer Form (und Bandmaske) zu.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | Geometrie stellt die Form dar. |
| Masken | double | Maske für das zugeschnittene Layer |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [RasterLayer](/psd/python-net/aspose.gis.raster/rasterlayer) | Das zugeschnittene Rasterlayer. Wenn keine Schnittpunkte gefunden werden, wird <see langword="null" /> zurückgegeben. |


### Method: crop(masks) {#crop_masks_2}


```
 crop(masks) 
```

Schneidet das Rasterlayer mit einer Bandmaske zu).

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Masken | double | Maske für das zugeschnittene Layer |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [RasterLayer](/psd/python-net/aspose.gis.raster/rasterlayer) | Das zugeschnittene Rasterlayer. Wenn keine Schnittpunkte gefunden werden, wird <see langword="null" /> zurückgegeben. |


### Method: get_band(index) {#get_band_index_3}


```
 get_band(index) 
```

Liefert ein Band anhand des angegebenen Index.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| index | int | Bandnummern beginnen bei 0 und ein Band wird als 0 angenommen, wenn es nicht angegeben ist. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IRasterBand](/psd/python-net/aspose.gis.raster/irasterband) | Gibt grundlegende Metadaten zu einem Rasterband zurück. |


### Method: get_extent() {#get_extent__4}


```
 get_extent() 
```

Berechnet den räumlichen Umfang dieses Layers.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | Ein räumlicher Ausdehnungsbereich dieser Schicht. |


### Method: get_spatial_point(cell_x, cell_y) {#get_spatial_point_cell_x_cell_y_5}


```
 get_spatial_point(cell_x, cell_y) 
```

Konvertiert die angegebene Spalte und Zeile in die räumliche Koordinate.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| cell_x | int | Der Wert für die Spalte (x-Koordinate). Die Nummerierung beginnt bei 0. |
| cell_y | int | Der Wert für die Zeile (y-Koordinate). Die Nummerierung beginnt bei 0. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IPoint](/psd/python-net/aspose.gis.geometries/ipoint/) | Gibt die x-Koordinate der oberen linken Ecke zurück, basierend auf einer Spalte und Zeile. |


### Method: get_statistics(band_index, exclude_nodata_value) {#get_statistics_band_index_exclude_nodata_value_6}


```
 get_statistics(band_index, exclude_nodata_value) 
```

Berechnet zusammenfassende Statistiken bestehend aus Anzahl, Summe, Mittelwert, Minimum, Maximum.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| band_index | int | Der Index des Bands. Die Nummerierung beginnt bei 0. |
| exclude_nodata_value | bool | Ermöglicht das Ausschließen von 'nodata'-Werten. Wenn 'excludeNodataValue' auf false gesetzt ist, werden alle Pixel berücksichtigt. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [RasterStatistics](/psd/python-net/aspose.gis.raster/rasterstatistics) | Die zusammenfassenden Statistiken. |


### Method: get_values(cell_x, cell_y) {#get_values_cell_x_cell_y_7}


```
 get_values(cell_x, cell_y) 
```

Liest die Werte in der angegebenen Zelle.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| cell_x | int | Der Wert für die Spalte (x-Koordinate). Die Nummerierung beginnt bei 0. |
| cell_y | int | Der Wert für die Zeile (y-Koordinate). Die Nummerierung beginnt bei 0. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IRasterValues](/psd/python-net/aspose.gis.raster/irastervalues) | Die Rasterwerte. |


### Method: get_values_dump(rect) {#get_values_dump_rect_8}


```
 get_values_dump(rect) 
```

Liest die Werte im angegebenen Block als eindimensionales Array.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| rect | [RasterRect](/psd/python-net/aspose.gis.raster/rasterrect) | Block von Rasterzellen, aus dem das Dump gelesen wird. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [IRasterValues[]](/psd/python-net/aspose.gis.raster/irastervalues) | Der Dump der Werte. |


### Method: warp(options) {#warp_options_9}


```
 warp(options) 
```

Verzerrt das Rasterlayer zu einem anderen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| options | [WarpOptions](/psd/python-net/aspose.gis.raster/warpoptions) | Optionen für das Reprojektionverfahren. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [RasterLayer](/psd/python-net/aspose.gis.raster/rasterlayer) | Die Warp-Rasterebene. |



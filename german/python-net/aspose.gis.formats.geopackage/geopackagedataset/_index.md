---
title: "GeoPackageDataset Klasse"
type: docs
weight: 10
url: /de/python-net/aspose.gis.formats.geopackage/geopackagedataset/
---

**Summary:** Represents a collection of feature layers and tile layers in GeoPackage format.

**Module:** [aspose.gis.formats.geopackage](/psd/python-net/aspose.gis.formats.geopackage/)

**Full Name:** aspose.gis.formats.geopackage.GeoPackageDataset

**Inheritance:** Dataset

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beschreibung** |
| :- | :- |
| [GeoPackageDataset(path, options)](#GeoPackageDataset_path_options_1) | Erstellt eine neue Instanz. |
## **Properties**
| **Name** | **Type** | **Access** | **Beschreibung** |
| :- | :- | :- | :- |
| can_create_layers | bool | r | Gibt einen Wert zurück, der angibt, ob dieser Datensatz Vektorebenen erstellen kann. |
| can_remove_layers | bool | r | Gibt einen Wert zurück, der angibt, ob dieser Datensatz Vektorebenen entfernen kann. |
| driver | [Driver](/psd/python-net/aspose.gis/driver) | r | Ruft den [GeoPackageDataset.driver](/psd/python-net/aspose.gis.formats.geopackage/geopackagedataset/) ab, der diesen Datensatz erstellt hat. |
| layers_count | int | r | Gibt die Anzahl der Ebenen in diesem Datensatz zurück. |
| tile_layers_count | int | r | Ruft die Anzahl der Kachelebenen in diesem Datensatz ab. |
## **Methods**
| **Name** | **Beschreibung** |
| :- | :- |
| [create(path, driver)](#create_path_driver_1) | Erstellt einen Datensatz. |
| [create(path, driver)](#create_path_driver_2) | Erstellt einen Datensatz. |
| [create(path, driver, options)](#create_path_driver_options_3) | Erstellt einen Datensatz. |
| [create(path, driver, options)](#create_path_driver_options_4) | Erstellt einen Datensatz. |
| [create_layer()](#create_layer__5) | Erstellt eine neue Vektorebene und öffnet sie zum Anhängen. |
| [create_layer(name, options, spatial_reference_system)](#create_layer_name_options_spatial_reference_system_6) | Erstellt eine neue Vektorebene mit dem angegebenen Namen und öffnet sie zum Anhängen. |
| [create_layer(name, spatial_reference_system)](#create_layer_name_spatial_reference_system_7) | Erstellt eine neue Vektorebene mit dem angegebenen Namen und öffnet sie zum Anhängen. |
| [create_layer(options, spatial_reference_system)](#create_layer_options_spatial_reference_system_8) | Erstellt eine neue Vektorebene und öffnet sie zum Anhängen. |
| [create_layer(spatial_reference_system)](#create_layer_spatial_reference_system_9) | Erstellt eine neue Vektorebene und öffnet sie zum Anhängen. |
| [edit_layer(name, options, spatial_reference_system)](#edit_layer_name_options_spatial_reference_system_10) | Diese Methode befindet sich noch in der Entwicklung. |
| [edit_layer_at(index, options, spatial_reference_system)](#edit_layer_at_index_options_spatial_reference_system_11) | Diese Methode befindet sich noch in der Entwicklung. |
| [get_layer_name(index)](#get_layer_name_index_12) | Gibt den Namen der Ebene am angegebenen Index zurück. |
| [get_tile_layer_name(index)](#get_tile_layer_name_index_13) | Ruft den Namen der Kachelebene am angegebenen Index ab. |
| [has_layer_with_name(name)](#has_layer_with_name_name_14) | Prüft, ob der aktuelle Datensatz eine Ebene mit einem bestimmten Namen hat |
| [open(path, driver)](#open_path_driver_15) | Öffnet den Datensatz. |
| [open(path, driver)](#open_path_driver_16) | Öffnet den Datensatz. |
| [open(path, driver, options)](#open_path_driver_options_17) | Öffnet den Datensatz. |
| [open(path, driver, options)](#open_path_driver_options_18) | Öffnet den Datensatz. |
| [open(path, options)](#open_path_options_19) | Factory-Methode zum Erstellen eines Datensatzes aus einer gpkg-Datei. |
| [open_layer(name, options)](#open_layer_name_options_20) | Öffnet die Ebene mit dem angegebenen Namen zum Lesen. |
| [open_layer_at(index, options)](#open_layer_at_index_options_21) | Öffnet die Ebene am angegebenen Index zum Lesen. |
| [open_layer_at(index, options)](#open_layer_at_index_options_22) | Öffnet die Ebene am angegebenen Index zum Lesen. |
| [open_tile_layer(name, options)](#open_tile_layer_name_options_23) | Öffnet die Kachelebene mit dem angegebenen Namen zum Lesen. |
| [open_tile_layer_at(index, options)](#open_tile_layer_at_index_options_24) | Öffnet die Kachelebene am angegebenen Index zum Lesen. |
| [remove_layer(name)](#remove_layer_name_25) | Entfernt die Vektorebene mit dem angegebenen Namen. |
| [remove_layer_at(index)](#remove_layer_at_index_26) | Entfernt die Vektorebene am angegebenen Index. |
| [rename_layer(current_name, new_name)](#rename_layer_current_name_new_name_27) | Ebene im Datensatz umbenennen |


### Constructor: GeoPackageDataset(path, options) {#GeoPackageDataset_path_options_1}


```
 GeoPackageDataset(path, options) 
```

Erstellt eine neue Instanz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Pfad zur gpkg-Datei. |
| options | [GeoPackageOptions](/psd/python-net/aspose.gis.formats.geopackage/geopackageoptions) | Einstellungen bezüglich der Besonderheiten beim Lesen der gpkg-Datei. |

### Method: create(path, driver)  [static] {#create_path_driver_1}


```
 create(path, driver) 
```

Erstellt einen Datensatz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Pfad | string | Pfad zum Datensatz. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Zu verwendender Treiber. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Dataset](/psd/python-net/aspose.gis/dataset) | Eine Instanz von [Dataset](/psd/python-net/aspose.gis/dataset/). |


### Method: create(path, driver)  [static] {#create_path_driver_2}


```
 create(path, driver) 
```

Erstellt einen Datensatz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Pfad zum Datensatz. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Zu verwendender Treiber. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Dataset](/psd/python-net/aspose.gis/dataset) | Eine Instanz von [Dataset](/psd/python-net/aspose.gis/dataset/). |


### Method: create(path, driver, options)  [static] {#create_path_driver_options_3}


```
 create(path, driver, options) 
```

Erstellt einen Datensatz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Pfad | string | Pfad zum Datensatz. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Zu verwendender Treiber. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Treiber-spezifische Optionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Dataset](/psd/python-net/aspose.gis/dataset) | Eine Instanz von [Dataset](/psd/python-net/aspose.gis/dataset/). |


### Method: create(path, driver, options)  [static] {#create_path_driver_options_4}


```
 create(path, driver, options) 
```

Erstellt einen Datensatz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Pfad zum Datensatz. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Zu verwendender Treiber. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Treiber-spezifische Optionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Dataset](/psd/python-net/aspose.gis/dataset) | Eine Instanz von [Dataset](/psd/python-net/aspose.gis/dataset/). |


### Method: create_layer() {#create_layer__5}


```
 create_layer() 
```

Erstellt eine neue Vektorebene und öffnet sie zum Anhängen.

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Eine [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) zum Schreiben geöffnet. |


### Method: create_layer(name, options, spatial_reference_system) {#create_layer_name_options_spatial_reference_system_6}


```
 create_layer(name, options, spatial_reference_system) 
```

Erstellt eine neue Vektorebene mit dem angegebenen Namen und öffnet sie zum Anhängen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name der Ebene. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Öffnungsoptionen. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Räumliches Referenzsystem der neuen Ebene. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Eine [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) zum Schreiben geöffnet. |


### Method: create_layer(name, spatial_reference_system) {#create_layer_name_spatial_reference_system_7}


```
 create_layer(name, spatial_reference_system) 
```

Erstellt eine neue Vektorebene mit dem angegebenen Namen und öffnet sie zum Anhängen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name der Ebene. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Räumliches Referenzsystem der neuen Ebene. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Eine [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) zum Schreiben geöffnet. |


### Method: create_layer(options, spatial_reference_system) {#create_layer_options_spatial_reference_system_8}


```
 create_layer(options, spatial_reference_system) 
```

Erstellt eine neue Vektorebene und öffnet sie zum Anhängen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Öffnungsoptionen. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Räumliches Referenzsystem der neuen Ebene. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Eine [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) zum Schreiben geöffnet. |


### Method: create_layer(spatial_reference_system) {#create_layer_spatial_reference_system_9}


```
 create_layer(spatial_reference_system) 
```

Erstellt eine neue Vektorebene und öffnet sie zum Anhängen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Räumliches Referenzsystem der neuen Ebene. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Eine [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) zum Schreiben geöffnet. |


### Method: edit_layer(name, options, spatial_reference_system) {#edit_layer_name_options_spatial_reference_system_10}


```
 edit_layer(name, options, spatial_reference_system) 
```

Diese Methode befindet sich noch in der Entwicklung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name der zu bearbeitenden Ebene. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Öffnungsoptionen. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Räumliches Referenzsystem für neue Geometrien. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) |


### Method: edit_layer_at(index, options, spatial_reference_system) {#edit_layer_at_index_options_spatial_reference_system_11}


```
 edit_layer_at(index, options, spatial_reference_system) 
```

Diese Methode befindet sich noch in der Entwicklung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| index | int | Index der zu bearbeitenden Ebene. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Öffnungsoptionen. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | Räumliches Referenzsystem für neue Geometrien. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) |


### Method: get_layer_name(index) {#get_layer_name_index_12}


```
 get_layer_name(index) 
```

Gibt den Namen der Ebene am angegebenen Index zurück.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| index | int | Index der Ebene. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| string | Name der Ebene. |


### Method: get_tile_layer_name(index) {#get_tile_layer_name_index_13}


```
 get_tile_layer_name(index) 
```

Ruft den Namen der Kachelebene am angegebenen Index ab.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| index | int | Index der Ebene. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| string | Name der Ebene. |


### Method: has_layer_with_name(name) {#has_layer_with_name_name_14}


```
 has_layer_with_name(name) 
```

Prüft, ob der aktuelle Datensatz eine Ebene mit einem bestimmten Namen hat

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name der Ebene |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | <see langword=\"true\" />, wenn das Dataset eine Ebene mit diesem Namen hat; andernfalls <see langword=\"false\" /> |


### Method: open(path, driver)  [static] {#open_path_driver_15}


```
 open(path, driver) 
```

Öffnet den Datensatz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Pfad | string | Pfad zum Datensatz. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Zu verwendender Treiber. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Dataset](/psd/python-net/aspose.gis/dataset) | Eine Instanz von [Dataset](/psd/python-net/aspose.gis/dataset/). |


### Method: open(path, driver)  [static] {#open_path_driver_16}


```
 open(path, driver) 
```

Öffnet den Datensatz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Pfad zum Datensatz. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Zu verwendender Treiber. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Dataset](/psd/python-net/aspose.gis/dataset) | Eine Instanz von [Dataset](/psd/python-net/aspose.gis/dataset/). |


### Method: open(path, driver, options)  [static] {#open_path_driver_options_17}


```
 open(path, driver, options) 
```

Öffnet den Datensatz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| Pfad | string | Pfad zum Datensatz. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Zu verwendender Treiber. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Treiber-spezifische Optionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Dataset](/psd/python-net/aspose.gis/dataset) | Eine Instanz von [Dataset](/psd/python-net/aspose.gis/dataset/). |


### Method: open(path, driver, options)  [static] {#open_path_driver_options_18}


```
 open(path, driver, options) 
```

Öffnet den Datensatz.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Pfad zum Datensatz. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | Zu verwendender Treiber. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Treiber-spezifische Optionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [Dataset](/psd/python-net/aspose.gis/dataset) | Eine Instanz von [Dataset](/psd/python-net/aspose.gis/dataset/). |


### Method: open(path, options)  [static] {#open_path_options_19}


```
 open(path, options) 
```

Factory-Methode zum Erstellen eines Datensatzes aus einer gpkg-Datei.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | Pfad zur gpkg-Datei. |
| options | [GeoPackageOptions](/psd/python-net/aspose.gis.formats.geopackage/geopackageoptions) | Einstellungen bezüglich der Besonderheiten beim Lesen der gpkg-Datei. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [GeoPackageDataset](/psd/python-net/aspose.gis.formats.geopackage/geopackagedataset) | [GeoPackageDataset](/psd/python-net/aspose.gis.formats.geopackage/geopackagedataset/) |


### Method: open_layer(name, options) {#open_layer_name_options_20}


```
 open_layer(name, options) 
```

Öffnet die Ebene mit dem angegebenen Namen zum Lesen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name der zu öffnenden Ebene. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Öffnungsoptionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Die Ebene wurde zum Lesen geöffnet. |


### Method: open_layer_at(index, options) {#open_layer_at_index_options_21}


```
 open_layer_at(index, options) 
```

Öffnet die Ebene am angegebenen Index zum Lesen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| index | int | Index der zu öffnenden Ebene. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | Öffnungsoptionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Die Ebene wurde zum Lesen geöffnet. |


### Method: open_layer_at(index, options) {#open_layer_at_index_options_22}


```
 open_layer_at(index, options) 
```

Öffnet die Ebene am angegebenen Index zum Lesen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| index | int | Index der zu öffnenden Ebene. |
| options | [GeoPackageOptions](/psd/python-net/aspose.gis.formats.geopackage/geopackageoptions) | Öffnungsoptionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | Die Ebene wurde zum Lesen geöffnet. |


### Method: open_tile_layer(name, options) {#open_tile_layer_name_options_23}


```
 open_tile_layer(name, options) 
```

Öffnet die Kachelebene mit dem angegebenen Namen zum Lesen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name der zu öffnenden Ebene. |
| options | [GeoPackageOptions](/psd/python-net/aspose.gis.formats.geopackage/geopackageoptions) | Öffnungsoptionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [XyzTiles](/psd/python-net/aspose.gis.formats.xyztile/xyztiles/) | Die zum Lesen geöffnete Kachelebene. |


### Method: open_tile_layer_at(index, options) {#open_tile_layer_at_index_options_24}


```
 open_tile_layer_at(index, options) 
```

Öffnet die Kachelebene am angegebenen Index zum Lesen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| index | int | Index der zu öffnenden Ebene. |
| options | [GeoPackageOptions](/psd/python-net/aspose.gis.formats.geopackage/geopackageoptions) | Öffnungsoptionen. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| [XyzTiles](/psd/python-net/aspose.gis.formats.xyztile/xyztiles/) | [XyzTiles](/psd/python-net/aspose.gis.formats.xyztile/xyztiles/) |


### Method: remove_layer(name) {#remove_layer_name_25}


```
 remove_layer(name) 
```

Entfernt die Vektorebene mit dem angegebenen Namen.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name der Ebene |

### Method: remove_layer_at(index) {#remove_layer_at_index_26}


```
 remove_layer_at(index) 
```

Entfernt die Vektorebene am angegebenen Index.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| index | int | Index der Ebene |

### Method: rename_layer(current_name, new_name) {#rename_layer_current_name_new_name_27}


```
 rename_layer(current_name, new_name) 
```

Ebene im Datensatz umbenennen

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| current_name | string | Aktueller Name der Ebene |
| new_name | string | Neuer Name für die Ebene |


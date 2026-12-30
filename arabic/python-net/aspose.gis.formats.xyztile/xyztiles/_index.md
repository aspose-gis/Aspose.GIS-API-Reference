---
title: "فئة XyzTiles"
type: docs
weight: 20
url: /ar/python-net/aspose.gis.formats.xyztile/xyztiles/
---

**Summary:** A XyzTiles provide access to [XyzTile](/psd/python-net/aspose.gis.formats.xyztile/xyztile/) objects.

**Module:** [aspose.gis.formats.xyztile](/psd/python-net/aspose.gis.formats.xyztile/)

**Full Name:** aspose.gis.formats.xyztile.XyzTiles

**Inheritance:** WebTiles

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [XyzTiles(connection)](#XyzTiles_connection_1) | إنشاء نسخة من [XyzTiles](/psd/python-net/aspose.gis.formats.xyztile/xyztiles/). |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [get_tile(zoom, x, y)](#get_tile_zoom_x_y_1) | يقوم بتحميل البلاط المحدد. |
| [get_tile(zoom, x, y, tile_size)](#get_tile_zoom_x_y_tile_size_2) | يقوم بتحميل البلاط المحدد. |
| [get_tiles(zoom, extent)](#get_tiles_zoom_extent_3) | يقوم بتحميل البلاط وفقًا لمربع الحد المكاني ومستوى التكبير. |
| [get_tiles(zoom, extent, tile_size)](#get_tiles_zoom_extent_tile_size_4) | يقوم بتحميل البلاط وفقًا لمربع الحد المكاني ومستوى التكبير. |


### Constructor: XyzTiles(connection) {#XyzTiles_connection_1}


```
 XyzTiles(connection) 
```

إنشاء نسخة من [XyzTiles](/psd/python-net/aspose.gis.formats.xyztile/xyztiles/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| connection | [XyzConnection](/psd/python-net/aspose.gis.formats.xyztile/xyzconnection) | اتصال يحتوي على خيارات الويب. |

### Method: get_tile(zoom, x, y) {#get_tile_zoom_x_y_1}


```
 get_tile(zoom, x, y) 
```

يقوم بتحميل البلاط المحدد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| تكبير | int | مستوى التكبير لتحميل البلاط. أعلى مستوى تكبير هو 0. معظم مزودي البلاط لديهم حوالي 22 مستوى تكبير كحد أقصى. |
| x | int | عمود x للبلاط. |
| y | int | صف y للبلاط. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [WebTile](/psd/python-net/aspose.gis.raster.web/webtile/) | بلاط الويب. |


### Method: get_tile(zoom, x, y, tile_size) {#get_tile_zoom_x_y_tile_size_2}


```
 get_tile(zoom, x, y, tile_size) 
```

يقوم بتحميل البلاط المحدد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| تكبير | int | مستوى التكبير لتحميل البلاط. أعلى مستوى تكبير هو 0. معظم مزودي البلاط لديهم حوالي 22 مستوى تكبير كحد أقصى. |
| x | int | عمود x للبلاط. |
| y | int | صف y للبلاط. |
| tile_size | int | حجم البلاط، القيمة الافتراضية هي 256 (وهو المعيار لحجم البلاط). |

**Returns**

| نوع | الوصف |
| :- | :- |
| [WebTile](/psd/python-net/aspose.gis.raster.web/webtile/) | بلاط الويب. |


### Method: get_tiles(zoom, extent) {#get_tiles_zoom_extent_3}


```
 get_tiles(zoom, extent) 
```

يقوم بتحميل البلاط وفقًا لمربع الحد المكاني ومستوى التكبير.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| تكبير | int | مستوى التكبير لتحميل البلاط. أعلى مستوى تكبير هو 0. معظم مزودي البلاط لديهم حوالي 22 مستوى تكبير كحد أقصى. |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | مربع الحد لتحميل البلاط. سيتم استخدام المرجع المكاني Wgs84 إذا لم يتم تحديده. |

**Returns**

| نوع | الوصف |
| :- | :- |
| System.Collections.Generic.IEnumerable<Aspose.Gis.Raster.Web.WebTile> | بلاط الويب. |


### Method: get_tiles(zoom, extent, tile_size) {#get_tiles_zoom_extent_tile_size_4}


```
 get_tiles(zoom, extent, tile_size) 
```

يقوم بتحميل البلاط وفقًا لمربع الحد المكاني ومستوى التكبير.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| تكبير | int | مستوى التكبير لتحميل البلاط. أعلى مستوى تكبير هو 0. معظم مزودي البلاط لديهم حوالي 22 مستوى تكبير كحد أقصى. |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | مربع الحد لتحميل البلاط. سيتم استخدام المرجع المكاني Wgs84 إذا لم يتم تحديده. |
| tile_size | int | حجم البلاط، القيمة الافتراضية هي 256 (وهو المعيار لحجم البلاط). |

**Returns**

| نوع | الوصف |
| :- | :- |
| System.Collections.Generic.IEnumerable<Aspose.Gis.Raster.Web.WebTile> | بلاط الويب. |



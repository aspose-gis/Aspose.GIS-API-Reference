---
title: "WebTile クラス"
type: docs
weight: 10
url: /ja/python-net/aspose.gis.raster.web/webtile/
---

**Summary:** Abstract Web Tile Model.

**Module:** [aspose.gis.raster.web](/psd/python-net/aspose.gis.raster.web/)

**Full Name:** aspose.gis.raster.web.WebTile

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| cell_x | int | r | タイルの X 列。 |
| cell_y | int | r | タイルの Y 行。 |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [as_binary()](#as_binary__1) | 画像のバイトシーケンスを返します |
| [as_path()](#as_path__2) | タイルの内容を Url またはファイルへのパスとして提示します。 |
| [as_raster()](#as_raster__3) | タイルコンテンツをラスターレイヤーとして表示します。 |
| [get_extent()](#get_extent__4) | このレイヤーの空間範囲を表示します。 |


### Method: as_binary() {#as_binary__1}


```
 as_binary() 
```

画像のバイトシーケンスを返します

**Returns**

| 型 | 説明 |
| :- | :- |
| byte | バイトシーケンス |


### Method: as_path() {#as_path__2}


```
 as_path() 
```

タイルの内容を Url またはファイルへのパスとして提示します。

**Returns**

| 型 | 説明 |
| :- | :- |
| string | ファイルへの URL またはパス |


### Method: as_raster() {#as_raster__3}


```
 as_raster() 
```

タイルコンテンツをラスターレイヤーとして表示します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [RasterLayer](/psd/python-net/aspose.gis.raster/rasterlayer) | ラスタ。 |


### Method: get_extent() {#get_extent__4}


```
 get_extent() 
```

このレイヤーの空間範囲を表示します。

**Returns**

| 型 | 説明 |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | このレイヤーの空間範囲。 |



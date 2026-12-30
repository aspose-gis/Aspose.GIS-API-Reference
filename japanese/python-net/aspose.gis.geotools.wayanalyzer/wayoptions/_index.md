---
title: "WayOptions クラス"
type: docs
weight: 20
url: /ja/python-net/aspose.gis.geotools.wayanalyzer/wayoptions/
---

**Summary:** Options to find a way on the map

**Module:** [aspose.gis.geotools.wayanalyzer](/psd/python-net/aspose.gis.geotools.wayanalyzer/)

**Full Name:** aspose.gis.geotools.wayanalyzer.WayOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [WayOptions(scale)](#WayOptions_scale_1) | デフォルトオプションを使用してインスタンスを作成します。 |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| goal_point | [Point](/psd/python-net/aspose.gis.geometries/point/) | r/w | 経路のゴールポイント |
| is_move_only_road | bool | r/w | 道路だけで経路を探す |
| is_scale_fixed | bool | r | スケールは一定です |
| 半径 | double | r/w | 検索用半径 |
| スケール | int | r/w | マップのスケール |
| start_point | [Point](/psd/python-net/aspose.gis.geometries/point/) | r/w | 経路の開始点 |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [clone()](#clone__1) | オブジェクトを相互にクローンします。 |


### Constructor: WayOptions(scale) {#WayOptions_scale_1}


```
 WayOptions(scale) 
```

デフォルトオプションを使用してインスタンスを作成します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| スケール | int | スケール定数 |

### Method: clone() {#clone__1}


```
 clone() 
```

オブジェクトを相互にクローンします。

**Returns**

| 型 | 説明 |
| :- | :- |
| [WayOptions](/psd/python-net/aspose.gis.geotools.wayanalyzer/wayoptions) | オブジェクトを相互にクローンする [WayOptions](/psd/python-net/aspose.gis.geotools.wayanalyzer/wayoptions/)。 |



---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbCoordinatePrecisionGrid メソッド。矩形内のすべての値が表現可能になるように新しい FileGdbCoordinatePrecisionGrid を作成します"
type: docs
weight: 20
url: /ja/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

`FileGdbCoordinatePrecisionGrid` を新規作成し、矩形内のすべての値が表現可能になるようにします。

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| p1 | IPoint | 矩形の一つの角。 |
| p2 | IPoint | 矩形の反対側の角。*p1* と同じ寸法である必要があります。 |

### 戻り値

矩形内のすべての値が表現可能になる `FileGdbCoordinatePrecisionGrid`。矩形外の値は表現できないため、FileGDB レイヤーに書き込まれるすべての座標は矩形内にある必要があります。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | *p1* と *p2* は有効な非空矩形を形成していません: *p1* または *p2* が空です。*p1* の 'HasZ' フラグは *p2* の 'HasZ' フラグと等しくありません。*p1* の 'HasM' フラグは *p2* の 'HasM' フラグと等しくありません。*p1* の 'X' 座標は *p2* の 'X' 座標と等しいです。*p1* の 'Y' 座標は *p2* の 'Y' 座標と等しいです。*p1* の 'Z' 座標は *p2* の 'Z' 座標と等しいです。*p1* の 'M' 座標は *p2* の 'M' 座標と等しいです。任意の座標が NaN または infinity です。 |

### 関連項目

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)



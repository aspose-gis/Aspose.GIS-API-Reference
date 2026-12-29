---
title: "インターフェイス ICircularString"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Geometries.ICircularString インターフェイス。ポイント間に円形補間を持つ多頂点曲線です。"
type: docs
weight: 2740
url: /ja/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

点間に円形補間を持つ複数頂点の曲線です。

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | このジオメトリの編集可能なコピーを取得します。 |

## 備考

`CircularString` は、端と端が接続された 1 つ以上の円弧セグメントで構成されます。最初の 3 点が最初のセグメントを定義します。最初の点は円弧の開始点です。2 番目の点は開始点でも終了点でもない円弧上の任意の中間点です。3 番目の点は円弧の終了点です。その後の円弧は中間点と終了点のみで定義され、開始点は前のセグメントの終了点として暗黙的に定義されます。

### 関連項目

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



---
title: "インターフェイス ICurve"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Geometries.ICurve インターフェイス。ICurve タイプ ICurve はポイントのシーケンスです。"
type: docs
weight: 2760
url: /ja/net/aspose.gis.geometries/icurve/
---
## ICurve interface

`ICurve` タイプのインターフェイスはポイントのシーケンスです。

```csharp
public interface ICurve : IGeometry
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [EndPoint](../../aspose.gis.geometries/icurve/endpoint/) { get; } | 曲線の終点のコピーを返します。 |
| [IsClosed](../../aspose.gis.geometries/icurve/isclosed/) { get; } | 曲線が閉じているかどうかを示す値を取得します。曲線は開始点が終点と等しい場合に閉じています。 |
| [StartPoint](../../aspose.gis.geometries/icurve/startpoint/) { get; } | 曲線の始点のコピーを返します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icurve/toeditable/)() | このジオメトリの編集可能なコピーを取得します。 |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry)() | デフォルトの `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。 |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry_1)(double) | 指定された `tolerance` を使用して、このジオメトリの近似または等価な非曲線バージョンを取得します。 |

### 関連項目

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



---
title: "DriverOptions.LinearizationTolerance"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "DriverOptions プロパティ。曲線ジオメトリを直線化するために使用する許容値"
type: docs
weight: 50
url: /ja/net/aspose.gis/driveroptions/linearizationtolerance/
---
## DriverOptions.LinearizationTolerance property

曲線ジオメトリを直線化するために使用する許容値。

```csharp
public double LinearizationTolerance { get; set; }
```

### Property Value

ジオメトリを追加する前に [`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/) に渡す許容値です。

## 備考

これは作成オプションです - 開くことには影響しません。ドライバーが非線形ジオメトリをサポートしていない場合、自動的に線形化されます。このプロパティは、線形化に使用される[`ToLinearGeometry`](../../../aspose.gis.geometries/geometry/tolineargeometry/)メソッドへの引数を指定します。

### 関連項目

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)



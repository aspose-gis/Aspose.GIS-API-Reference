---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileDriver メソッド。指定された空間参照系がドライバーでサポートされているかどうかを判断します"
type: docs
weight: 100
url: /ja/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

指定された空間参照系がドライバでサポートされているかどうかを判定します。

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | 空間参照系。 |

### 戻り値

ブール値で、指定された空間参照系がドライバーでサポートされているかを示します。`null` は任意のドライバーでサポートされているとみなされます。

## 備考

空間参照系がサポートされていない場合に、それを [`CreateLayer`](../createlayer/) メソッドに渡すと、NotSupportedException がスローされます。

### 関連項目

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)



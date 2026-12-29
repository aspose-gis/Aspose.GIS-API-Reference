---
title: "MultiStreamPath.Location"
second_title: "Aspose.GIS for .NET API 参考"
description: "MultiStreamPath 属性。获取此 AbstractPath 的位置的字符串表示形式。"
type: docs
weight: 20
url: /zh/net/aspose.gis/multistreampath/location/
---
## MultiStreamPath.Location property

获取此 `AbstractPath` 位置的字符串表示。

```csharp
public override string Location { get; }
```

## 备注

任意两个[`AbstractPath`](../../abstractpath/)s，如果它们的 `Location` 相等，则指向同一个文件或目录。字符串表示必须使用[`Separator`](../separator/)来分隔目录层级。举例来说，对于本地文件系统，位置是文件系统路径；对于 Azure Blob，则可以是 Blob 容器内的 Blob 路径。

### 另见

* class [MultiStreamPath](../)
* namespace [Aspose.Gis](../../multistreampath/)
* assembly [Aspose.GIS](../../../)



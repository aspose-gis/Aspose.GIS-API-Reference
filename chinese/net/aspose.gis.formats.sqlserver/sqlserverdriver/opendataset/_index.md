---
title: "SqlServerDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API 参考"
description: "SqlServerDriver 方法。打开数据集"
type: docs
weight: 10
url: /zh/net/aspose.gis.formats.sqlserver/sqlserverdriver/opendataset/
---
## SqlServerDriver.OpenDataset method

打开数据集。

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IDbConnection | 已打开到数据库的连接。 |

### 返回值

[`Dataset`](../../../aspose.gis/dataset/) 的实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 连接是 `null`。 |
| [GisException](../../../aspose.gis/gisexception/) | Feature.GetValues |
| IOException | 发生了 I/O 错误。 |

### 另见

* class [Dataset](../../../aspose.gis/dataset/)
* class [SqlServerDriver](../)
* namespace [Aspose.Gis.Formats.SqlServer](../../sqlserverdriver/)
* assembly [Aspose.GIS](../../../)



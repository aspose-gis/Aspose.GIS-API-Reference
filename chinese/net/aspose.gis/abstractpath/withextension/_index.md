---
title: "AbstractPath.WithExtension"
second_title: "Aspose.GIS for .NET API 参考"
description: "AbstractPath 方法。返回一个将文件扩展名更改为指定值的新 AbstractPath"
type: docs
weight: 130
url: /zh/net/aspose.gis/abstractpath/withextension/
---
## AbstractPath.WithExtension method

返回一个将文件扩展名更改为指定值的新 [`AbstractPath`](../)。

```csharp
public virtual AbstractPath WithExtension(string newExtension)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newExtension | 字符串 | 一个新的扩展名。 |

### 返回值

一个新的[`AbstractPath`](../)，指向同一目录中的文件，但使用新的扩展名。

## 备注

通常，子类不应覆盖此方法。默认实现会替换扩展名并调用[`WithLocation`](../withlocation/)。

### 另见

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)



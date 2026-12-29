---
title: "FileGdbOptions.ObjectIdFieldName"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FileGdbOptions プロパティ。オブジェクト ID フィールドの名前"
type: docs
weight: 90
url: /ja/net/aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/
---
## FileGdbOptions.ObjectIdFieldName property

オブジェクト ID フィールドの名前。

```csharp
public string ObjectIdFieldName { get; set; }
```

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | 値は有効なフィールド名ではありません。有効なフィールド名は次の条件を満たす必要があります：`null` でなく空でもないこと、ラテン文字またはアンダースコアで始まること、ラテン文字、数字、またはアンダースコアのみで構成されていること |

## 備考

これは作成オプションであり、読み取りや編集には影響しません。オブジェクト ID フィールド（列）の名前を定義します。既定は "OBJECTID" です。[`Attributes`](../../../aspose.gis/vectorlayer/attributes/) のいずれかの属性の名前がこのプロパティの値と同じ場合、その属性は名前が変更されます。

### 関連項目

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



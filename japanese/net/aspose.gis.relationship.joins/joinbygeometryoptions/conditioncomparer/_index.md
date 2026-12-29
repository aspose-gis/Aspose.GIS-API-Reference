---
title: "JoinByGeometryOptions.ConditionComparer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "JoinByGeometryOptions プロパティ。2 つのレイヤーのフィーチャーがクエリ内でどのように関連付けられるかを、フィーチャーの値を比較する際に使用するロジックを指定して定義します"
type: docs
weight: 20
url: /ja/net/aspose.gis.relationship.joins/joinbygeometryoptions/conditioncomparer/
---
## JoinByGeometryOptions.ConditionComparer property

2つのレイヤーのフィーチャーがクエリ内でどのように関連付けられるかを定義し、フィーチャーの値を比較する際に使用するロジックを指定します。

```csharp
public IEqualityComparer<object> ConditionComparer { get; set; }
```

## 備考

デフォルトでは、2 つのオブジェクトが等しいかどうかを判定します：

```csharp
EqualityComparer<object>.Default;  
```

### 関連項目

* class [JoinByGeometryOptions](../)
* namespace [Aspose.Gis.Relationship.Joins](../../joinbygeometryoptions/)
* assembly [Aspose.GIS](../../../)



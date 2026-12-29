---
title: "クラス Identifier"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.Identifier クラス。識別子（オブジェクトの外部記述への参照）を表します。WKT から SRS を作成する場合、Identifier は AUTHORITY キーワードに対応します。"
type: docs
weight: 4610
url: /ja/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

識別子（オブジェクトの外部記述への参照）を表します。WKT から SRS を作成する場合、`Identifier` は "AUTHORITY" キーワードに対応します。

```csharp
public class Identifier : IEquatable<Identifier>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Identifier](identifier/)(string, string) | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | 権限の名前で、[`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/) を付与したものです。 |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | [`AuthorityName`](./authorityname/) 内でオブジェクトを表すユニークな方法です。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | コード *epsgCode* の EPSG 識別子を表す新しい Identifier を作成します。 |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | 現在のオブジェクトが同じ型の別のオブジェクトと等しいかどうかを示します。 |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | 指定されたオブジェクトが現在のオブジェクトと等しいかどうかを判定します。 |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | このオブジェクトが有効な EPSG 識別子を表す場合（例：権限名が "EPSG" で、権限固有識別子が整数の場合）- それを返します。そうでない場合は -1 を返します。 |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | デフォルトのハッシュ関数として機能します。 |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | 演算子 == を実装します。 |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | 演算子 != を実装します。 |

## 例

WGS 84 空間参照系は EPSG コード 4326 を持つため、識別子が含まれている可能性があります:

```csharp
new  {  = "EPSG",  = 4326 };
```

WGS 84 楕円体は EPSG コード 7030 を持ち、識別子が含まれている可能性があります:

```csharp
new  {  = "EPSG",  = 7030 };
```

### 関連項目

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



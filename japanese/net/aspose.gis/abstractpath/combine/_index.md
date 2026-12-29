---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "AbstractPath メソッド。この AbstractPath と指定されたパスコンポーネントを結合します。"
type: docs
weight: 50
url: /ja/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

この [`AbstractPath`](../) と指定されたパスコンポーネントを結合します。

```csharp
public virtual AbstractPath Combine(string location)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| location | String | この [`AbstractPath`](../) に追加するパスコンポーネントです。 |

### 戻り値

この [`AbstractPath`](../) と引数の場所を組み合わせた [`Location`](../location/) を指す新しい [`AbstractPath`](../) です。

## 備考

通常、このメソッドは継承クラスでオーバーライドすべきではありません。デフォルト実装はこの [`Location`](../location/) と引数を連結し、連結した文字列を引数として [`WithLocation`](../withlocation/) メソッドを呼び出します。結合結果は以下のように定義されます：引数が [`Separator`](../separator/) で始まる場合、結合結果は引数と同じになります；それ以外で、[`Location`](../location/) が [`Separator`](../separator/) で終わる場合、結合結果は ` + ` と等しくなります；それ以外の場合、結果は ` + + ` と等しくなります。

### 関連項目

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)



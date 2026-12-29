---
title: "AbstractPath.GetFileName"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "AbstractPath メソッド。 この AbstractPath のファイル名と拡張子を返します。"
type: docs
weight: 80
url: /ja/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

この [`AbstractPath`](../) のファイル名と拡張子を返します。

```csharp
public string GetFileName()
```

### 戻り値

[`Location`](../location/) の最後の [`Separator`](../separator/) 文字の後の文字列です。最後の文字が [`Separator`](../separator/) 文字である場合、空文字列が返されます。[`Location`](../location/) に [`Separator`](../separator/) 文字が存在しない場合、[`Location`](../location/) 自体が返されます。

## 例

`AbstractPath` の [`Location`](../location/) が `\"/directory/file.txt\"` で、[`Separator`](../separator/) が '/' の場合、このメソッドは `\"file.txt\"` を返します。

### 関連項目

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)



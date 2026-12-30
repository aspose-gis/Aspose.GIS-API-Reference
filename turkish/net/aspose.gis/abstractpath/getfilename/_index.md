---
title: "AbstractPath.GetFileName"
second_title: "Aspose.GIS for .NET API Referansı"
description: "AbstractPath yöntemi. Bu AbstractPath'in dosya adını ve uzantısını döndürür."
type: docs
weight: 80
url: /tr/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Bu [`AbstractPath`](../) nesnesinin dosya adını ve uzantısını döndürür.

```csharp
public string GetFileName()
```

### Dönüş Değeri

`[`Location`](../location/)` içindeki son [`Separator`](../separator/) karakterinden sonraki karakterler. Eğer son karakter [`Separator`](../separator/) ise, boş bir dize döndürülür. Eğer [`Location`](../location/) içinde hiç [`Separator`](../separator/) karakteri yoksa, [`Location`](../location/) kendisi döndürülür.

## Örnekler

`[`Location`](../location/)` değeri `\"/directory/file.txt\"` ve [`Separator`](../separator/) değeri '/' olan bir `AbstractPath` için, bu yöntem `\"file.txt\"` döndürür.

### Ayrıca Bakınız

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)



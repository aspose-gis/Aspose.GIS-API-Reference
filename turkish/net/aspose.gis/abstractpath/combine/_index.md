---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS for .NET API Referansı"
description: "AbstractPath yöntemi. Bu AbstractPath'i belirtilen yol bileşenleriyle birleştirir."
type: docs
weight: 50
url: /tr/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Bu [`AbstractPath`](../) öğesini belirtilen yol bileşenleriyle birleştirir.

```csharp
public virtual AbstractPath Combine(string location)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| location | String | Bu [`AbstractPath`](../)'a eklenecek bir yol bileşeni. |

### Dönüş Değeri

Bu [`AbstractPath`](../) ve argümanın konumlarının birleşiminden oluşan bir [`Location`](../location/) gösteren yeni bir [`AbstractPath`](../).

## Açıklamalar

Genellikle bu yöntem bir türev tarafından geçersiz kılınmamalıdır. Varsayılan uygulama, bu [`Location`](../location/) değerini argümanla birleştirir ve birleştirilmiş dizeyi argüman olarak [`WithLocation`](../withlocation/) yöntemine çağırır. Birleşim sonucu aşağıdaki şekilde tanımlanır: Argüman [`Separator`](../separator/) ile başlıyorsa, birleşim sonucu argümana eşittir; Aksi takdirde, eğer [`Location`](../location/) [`Separator`](../separator/) ile bitiyorsa, birleşim sonucu ` + ` olur; Aksi takdirde, sonuç ` + + ` olur.

### Ayrıca Bakınız

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)



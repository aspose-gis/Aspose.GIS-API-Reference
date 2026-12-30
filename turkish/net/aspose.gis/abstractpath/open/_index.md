---
title: "AbstractPath.Open"
second_title: "Aspose.GIS for .NET API Referansı"
description: "AbstractPath yöntemi. Bu AbstractPath'i dosya olarak açar."
type: docs
weight: 120
url: /tr/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Bu `AbstractPath`'i bir dosya olarak açar.

```csharp
public abstract Stream Open(FileAccess access)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| erişim | FileAccess | Bir Stream üzerinde gerçekleştirilebilecek işlem alt kümesini belirtir. |

### Dönüş Değeri

Belirtilen FileAccess ile açılmış bir Stream.

## Açıklamalar

*access* bayrağı Write olarak ayarlanmışsa ve dosya mevcut değilse, bir türev sınıf bunu oluşturmalıdır. `AbstractPath`, `Aspose.GIS` tarafından birden çok kez açılabilir. Bu, bir dosyayı bağımsız birden çok stream ile okuyabilmek için gereklidir. Sonucu önbelleğe almamalı, bu yöntemin her çağrıldığında yeni bir Stream döndürmelisiniz.

### Ayrıca Bakınız

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)



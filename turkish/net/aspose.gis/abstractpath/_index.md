---
title: "Sınıf AbstractPath"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.AbstractPath sınıfı. Bir AbstractPath, yerel dosya sistemi, uzak dosya depolama veya ZIP arşivi gibi dosya sistemine benzer bir ortamda benzersiz bir konum belirten sınıflar için temel sınıftır."
type: docs
weight: 10
url: /tr/net/aspose.gis/abstractpath/
---
## AbstractPath class

`AbstractPath` bir temel sınıftır; yerel dosya sistemi, uzak dosya depolama veya bir ZIP arşivi gibi dosya sistemine benzer bir ortamda benzersiz bir konum belirten sınıflar için kullanılır.

```csharp
public abstract class AbstractPath
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Bu `AbstractPath` konumunun dize temsilini alır. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | [`Location`](./location/) dizesinin dizin seviyelerini ayırmak için kullanılan ayırıcı karakteri alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Yerel dosya sisteminde bir konumu temsil eden bir `AbstractPath` oluşturur. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Bir Stream'ten bir `AbstractPath` oluşturur. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Bu `AbstractPath`'i belirtilen yol bileşenleriyle birleştirir. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Bu yolun işaret ettiği dosyayı siler. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Bu `AbstractPath`'in uzantısını döndürür. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Bu `AbstractPath`'in dosya adını ve uzantısını döndürür. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Bu `AbstractPath`'in uzantısız dosya adını döndürür. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Bu yolun, okunmak üzere açılabilecek mevcut bir dosyaya işaret edip etmediğini gösteren bir değer alır. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Bu `AbstractPath` bir dizinse, içinde bulunan yolları döndürür. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Bu `AbstractPath`'i bir dosya olarak açar. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Dosya uzantısı belirtilen değere değiştirilen yeni bir `AbstractPath` döndürür. |

## Açıklamalar

Bir `AbstractPath`, yerel dosya sisteminde bir konum, uzak bir dosya sisteminde bir konum veya Azure Blob depolama gibi harici bir depolama vb. belirtebilir. Konum, mevcut ya da mevcut olmayan dosya benzeri nesnelere, dizin benzeri nesnelere işaret edebilir veya ait olduğu ortam için makul olan başka bir anlam taşıyabilir. Örneğin, yerel dosya sisteminde bir konumu temsil eden bir `AbstractPath` türevi, mevcut bir dosya, dizin ya da henüz oluşturulmamış bir dosya sistemi konumuna işaret edebilir. `Aspose.GIS` için yeni bir dosya sistemi benzeri depolama kullanılabilir kılmak amacıyla bu sınıftan miras alınmalı ve soyut metodları uygulanmalıdır.

### Ayrıca Bakınız

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



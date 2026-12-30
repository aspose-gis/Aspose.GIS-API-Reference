---
title: "MultiStreamPath Sınıfı"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.MultiStreamPath sınıfı. Bu sınıf, birden fazla dosya içeren formatlarla çalışır."
type: docs
weight: 3430
url: /tr/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Bu sınıf, birden fazla dosya içeren formatlarla çalışır.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | `MultiStreamPath` örneği oluştur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Bu `AbstractPath` konumunun dize temsilini alır. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | [`Location`](./location/) dizesinin dizin seviyelerini ayırmak için kullanılan ayırıcı karakteri alır. |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Dosya adlarına eşlenen gerçek akışların bir kümesi. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Bu [`AbstractPath`](../abstractpath/) öğesini belirtilen yol bileşenleriyle birleştirir. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Bu yolun işaret ettiği dosyayı siler. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Nesneyi ve içeriğini yok et. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Bu [`AbstractPath`](../abstractpath/) öğesinin uzantısını döndürür. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Bu [`AbstractPath`](../abstractpath/) öğesinin dosya adını ve uzantısını döndürür. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Bu [`AbstractPath`](../abstractpath/) öğesinin uzantısız dosya adını döndürür. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Bu yolun, okunmak üzere açılabilecek mevcut bir dosyaya işaret edip etmediğini gösteren bir değer alır. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Bu `AbstractPath` bir dizinse, içinde bulunan yolları döndürür. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Veriye erişmek için bir yol sağlayan açık akış çoklu dosya formatları kümesini soyutlar. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Dosya uzantısı belirtilen değere değiştirilen yeni bir [`AbstractPath`](../abstractpath/) döndürür. |

### Ayrıca Bakınız

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



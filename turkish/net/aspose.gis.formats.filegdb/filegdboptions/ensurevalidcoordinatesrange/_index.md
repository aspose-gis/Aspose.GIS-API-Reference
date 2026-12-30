---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FileGdbOptions özelliği. Koordinatların geçerli aralıkta olup olmaması"
type: docs
weight: 30
url: /tr/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Koordinatların geçerli aralıkta olup olmaması.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Açıklamalar

Bu bir oluşturma seçeneğidir ve okuma ve düzenlemeyi etkilemez. `true` olarak ayarlanırsa, geçerli aralığın dışındaki değerlerle bir koordinat yazılmaya çalışıldığında bir istisna fırlatılır. `false` olarak ayarlanırsa, böyle bir koordinat sessizce yazılır. Geçerli aralık, [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) tarafından tanımlanır. Geçerli aralığın koordinat hassasiyet ızgarasından nasıl belirlendiğini okumak için [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) belgesine bakın. Varsayılan değer `false`'dur.

### Ayrıca Bakınız

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



---
title: "GmlOptions.SchemaLocation"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GmlOptions özelliği. Boşlukla ayrılmış URI çiftleri listesi. Her çiftin ilk URI'si ad alanının URI'si, ikinci URI ise ad alanının XML şemasının yolu. null olarak ayarlanırsa GmlDriver, belge kök öğesinden schemaLocation'ı okumayı deneyecektir. Varsayılan değer null'dur."
type: docs
weight: 50
url: /tr/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Boşlukla ayrılmış URI çiftleri listesi. Her çiftin ilk URI'si ad alanının URI'si, ikinci URI ise ad alanının XML şemasının yoludur. `null` olarak ayarlanırsa, [`GmlDriver`](../../gmldriver/) belge kök öğesinden schemaLocation'ı okumayı deneyecektir. Varsayılan değer `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Açıklamalar

Aspose.GIS, GML dosyasının XML şemasını [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/) oluşturmak için kullanır. Varsayılan olarak, şema konumu schemaLocation özniteliğinden çıkarılır. Böyle bir öznitelik yoksa veya geçersiz bir konuma işaret ediyorsa, Aspose.GIS GML dosyasını okuyamaz. Bu durumda bu seçeneği ayarlayın, böylece Aspose.GIS şemayı yükleyebilir.

## Örnekler

"http://site.com/namespace http://site.com/schema.xsd"

### Ayrıca Bakınız

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



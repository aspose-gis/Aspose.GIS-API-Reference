---
title: "PostGisDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "PostGisDriver मेथड। डेटासेट खोलता है"
type: docs
weight: 30
url: /hi/net/aspose.gis.formats.postgis/postgisdriver/opendataset/
---
## PostGisDriver.OpenDataset method

डेटासेट खोलता है।

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| कनेक्शन | IDbConnection | डेटाबेस से कनेक्शन खोला गया। |

### रिटर्न वैल्यू

एक उदाहरण [`Dataset`](../../../aspose.gis/dataset/) का।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | कनेक्शन `null` है। |
| [GisException](../../../aspose.gis/gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [Dataset](../../../aspose.gis/dataset/)
* class [PostGisDriver](../)
* namespace [Aspose.Gis.Formats.PostGis](../../postgisdriver/)
* assembly [Aspose.GIS](../../../)



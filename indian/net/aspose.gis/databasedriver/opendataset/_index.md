---
title: "DatabaseDriver.OpenDataset"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "DatabaseDriver मेथड। डेटासेट को खोलता है।"
type: docs
weight: 10
url: /hi/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

डेटासेट खोलता है।

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| कनेक्शन | IDbConnection | डेटाबेस से कनेक्शन खोला गया। |

### रिटर्न वैल्यू

[`Dataset`](../../dataset/) का एक इंस्टेंस।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | कनेक्शन `null` है। |
| [GisException](../../gisexception/) | डेटासेट पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)



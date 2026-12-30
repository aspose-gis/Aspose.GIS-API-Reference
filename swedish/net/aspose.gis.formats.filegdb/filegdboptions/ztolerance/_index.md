---
title: "FileGdbOptions.ZTolerance"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileGdbOptions egenskap. Z-snappningstolerans"
type: docs
weight: 110
url: /sv/net/aspose.gis.formats.filegdb/filegdboptions/ztolerance/
---
## FileGdbOptions.ZTolerance property

Z-snappningstolerans.

```csharp
public double? ZTolerance { get; set; }
```

## Anmärkningar

Det här är ett skapandealternativ och påverkar inte läsning och redigering. Denna parameter styr en snäppningstolerans som används för avancerade ArcGIS-funktioner. Den påverkar inte Aspose.GIS:s beteende, men den kan användas av ArcGIS. Enheten för parametern är enheten för det rumsliga referenssystemet. Om den sätts till `null` används standardvärdet. Om det rumsliga referenssystemet är okänt eller har färre än tre dimensioner är standardvärdet 0.001. Om det rumsliga referenssystemet har tre dimensioner är standardvärdet 0.001 meter omvandlat till enheten för den tredje dimensionen.

### Se även

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



---
title: "FileGdbOptions.XYTolerance"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileGdbOptions egenskap. X- och Y-snäppningstolerans"
type: docs
weight: 100
url: /sv/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

X- och Y-snappningstolerans.

```csharp
public double? XYTolerance { get; set; }
```

## Anmärkningar

Det här är ett skapandealternativ och påverkar inte läsning och redigering. Denna parameter styr en snäppningstolerans som används för avancerade ArcGIS-funktioner. Den påverkar inte Aspose.GIS:s beteende, men den kan användas av ArcGIS. Enheten för parametern är enheten för det rumsliga referenssystemet. Om den sätts till `null` används standardvärdet. Standardvärdet beror på det rumsliga referenssystemet och är lika med 0.000000008983153 grader för geografiska system eller 0.001 meter för projicerade system (värden omvandlas till enheter för det rumsliga referenssystemet). Om det rumsliga referenssystemet är okänt är standardvärdet 0.001.

### Se även

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



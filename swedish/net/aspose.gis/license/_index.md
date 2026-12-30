---
title: "Klass License"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.License-klass. Tillhandahåller metoder för att licensiera komponenten"
type: docs
weight: 3410
url: /sv/net/aspose.gis/license/
---
## License class

Tillhandahåller metoder för att licensiera komponenten.

```csharp
public class License
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [License](license/)() | Initierar en ny instans av denna klass. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense)(Stream) | Licensierar komponenten. |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense_1)(string) | Licensierar komponenten. |

## Exempel

I det här exemplet kommer ett försök att hitta en licensfil med namnet MyLicense.lic i mappen som innehåller komponenten, i mappen som innehåller den anropande samlingen, i mappen för startsamlingen och sedan i de inbäddade resurserna i den anropande samlingen.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

komponentens jar-fil:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Se även

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



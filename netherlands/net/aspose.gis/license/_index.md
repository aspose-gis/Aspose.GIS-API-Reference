---
title: "Klasse License"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.License klasse. Biedt methoden om het component te licentiëren"
type: docs
weight: 3410
url: /nl/net/aspose.gis/license/
---
## License class

Biedt methoden om het component te licentiëren.

```csharp
public class License
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [License](license/)() | Initialiseert een nieuwe instantie van deze klasse. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense)(Stream) | Licentieert het component. |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense_1)(string) | Licentieert het component. |

## Voorbeelden

In dit voorbeeld wordt geprobeerd een licentiebestand met de naam MyLicense.lic te vinden in de map die het component bevat, in de map die de aanroepende assembly bevat, in de map van de entry-assembly en vervolgens in de ingebedde bronnen van de aanroepende assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

het component‑jar‑bestand:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Zie ook

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



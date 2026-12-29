---
title: "Classe License"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.License. Fornisce metodi per licenziare il componente"
type: docs
weight: 3410
url: /it/net/aspose.gis/license/
---
## License class

Fornisce metodi per licenziare il componente.

```csharp
public class License
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [License](license/)() | Inizializza una nuova istanza di questa classe. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense)(Stream) | Licenzia il componente. |
| [SetLicense](../../aspose.gis/license/setlicense/#setlicense_1)(string) | Licenzia il componente. |

## Esempi

In questo esempio, verrà tentato di trovare un file di licenza chiamato MyLicense.lic nella cartella che contiene il componente, nella cartella che contiene l'assembly chiamante, nella cartella dell'assembly di ingresso e poi nelle risorse incorporate dell'assembly chiamante.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

Il file jar del componente:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Vedi anche

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


